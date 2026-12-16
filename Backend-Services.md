# G. Backend Services

## Purpose

This page explains how each backend service is set up for ShiftCover (Firebase project `shift-cover-t2hgk4`, Blaze plan) and how the app uses it.

## Authentication

**Service:** Firebase Authentication

| Setting | Value |
|---|---|
| Sign-in method | **Email/Password** only |
| Other providers | None. FlutterFlow generated helper code for Google and Apple sign-in, but the app doesn't call it |
| Users collection | `users`. Each account's document is `users/{uid}` |
| Login page / home page | Login / MyShifts |
| Where it is set | Firebase Console > Authentication > Sign-in method; FlutterFlow > Settings > Firebase > Authentication |

### How It Works

ShiftCover doesn't use FlutterFlow's built-in auth actions. Every auth operation goes through the custom action **`shiftCoverAuthFlow`** (operations listed on the [API Documentation](API-Documentation#internal-api-custom-actions) page).

1. **Sign up:** checks that the password is at least 8 characters, includes a number, and matches the confirmation. Then it creates the account and the `users/{uid}` document (`profileComplete: false`) and logs `sign_up`.
2. **Log in:** checks the email format, signs in, and creates `users/{uid}` if it's missing.
3. **Routing:** users with `profileComplete: false` go to ProfileSetup. Everyone else goes to MyShifts.
4. **Password reset:** sends a Firebase reset email.
5. **Log out:** signs out and returns to Login.

### Roles and Access

- Access comes from the user's **workplace membership**, stored in `workplace_members/{uid}` with `workplaceId`, `role` (`employee` or `manager`), and `active`.
- The person who creates a workplace becomes its manager. Others join with a single-use invite code that sets their role and expires after seven days.
- Managers can assign and cancel shifts, create invites, and approve or reject claims, only for their own workplace.
- A user's job title on their profile describes their work only. It does not give manager access.

## Cloud Functions

**Service:** Cloud Functions for Firebase (requires the Blaze plan).

| Function | Trigger | What it does | Deployed from |
|---|---|---|---|
| `shiftCoverWorkplace` | Callable (2nd gen) | All workplace, shift, and coverage request changes, after checking membership and role | Separate functions codebase (Firebase CLI) |
| `shiftCoverRecommendations` | Callable | **Not deployed yet (US5).** Will rank coworkers to cover a shift | Planned |
| `onCoverageRequestWrite` | Firestore `coverage_requests/{id}` written | Sends notifications when a request is posted, claimed, approved, rejected, or withdrawn | FlutterFlow custom Cloud Function |
| `coverageTimeChecks` | Scheduled, every 15 minutes | Unclaimed-shift warnings (24 h and 2 h), pending-approval reminders (12 h), and shift-day reminders | FlutterFlow custom Cloud Function |
| `addFcmToken` | Callable | Saves device push tokens | FlutterFlow (push notifications) |
| `sendPushNotificationsTrigger` | Firestore `ff_push_notifications` created | Sends queued pushes through FCM | FlutterFlow (push notifications) |
| `onUserDeleted` | Auth account deleted | Deletes `users/{uid}` | FlutterFlow |

### Who Gets Notified

| Event | Recipients |
|---|---|
| Request posted | Managers and coworkers with the same job role |
| Request claimed | The requester, and managers ("Approval needed") |
| Approved or rejected | The requester and the claimer |
| Withdrawn | The claimer (if any) and managers |
| Still unclaimed 24 h / 2 h before the shift | The requester and managers |
| Claim still pending 12 h before the shift | Managers |
| Shift day | The coworker covering the shift |

Notification times are shown in `America/New_York` by default. Set the `SHIFTCOVER_TIME_ZONE` environment variable on the functions to change it. Each notification has a fixed ID, so a retried event never sends a duplicate.

### Deployment

- **FlutterFlow functions** (`onCoverageRequestWrite`, `coverageTimeChecks`, push functions, `onUserDeleted`): deploy from **FlutterFlow > Cloud Functions** on the **main** branch. Functions can't be deployed from a FlutterFlow branch.
- **Callable functions** (`shiftCoverWorkplace`, and `shiftCoverRecommendations` once US5 is built): deploy with `firebase deploy --only functions` from their own codebase. When the CLI asks whether to delete functions it doesn't recognize, answer **No**, so the FlutterFlow functions stay deployed.
- **Logs:** Firebase Console > Functions > Logs.

## Database Security

Firestore rules are managed in **Firebase Console > Firestore Database > Rules**. Do **not** deploy rules from FlutterFlow: FlutterFlow only knows its own schema and would overwrite the workplace rules.

### Firestore Rules Summary

The rules follow one idea: the app can **read** what a user's workplace role allows, but workplace data is only **written** by the `shiftCoverWorkplace` function, which runs with admin access and skips the rules.

| Collection | Read | Write from the app |
|---|---|---|
| `users/{uid}` | The owner only | The owner only |
| `workplace_members/{uid}` | Your own membership; managers can read and list their workplace's members | None (server only) |
| `workplaces/{id}` | Active members of that workplace | None (server only) |
| `workplace_invites` | Nobody | None (server only) |
| `shifts` | The assigned employee, or a manager of the workplace | None (server only) |
| `coverage_requests` | Active members of the same workplace. Requests without a `workplaceId` are denied | None (server only) |
| `notifications` | The recipient only | The recipient can update their own (used to mark as read). Create and delete are blocked |
| `nps_responses/{uid}` | The owner only | The owner only, with exactly `user_id`, `score` (whole number 0-10), `role` (must match their real workplace role), and a server `timestamp` |
| Any other collection | Only the FlutterFlow test account (`firebase@flutterflow.io`). The temporary open window ended on Nov 22, 2026 | Same |

Helper functions in the rules:

- `coworker(w)`: the user is signed in and is an **active** `employee` or `manager` of workplace `w`
- `manager(w)`: `coworker(w)` and the role is `manager`
- `surveyRole()`: the role an NPS answer must be saved with
- `validProfile(d)`: profile checks (name up to 80 characters, job role up to 60). Defined but not used by any rule yet

### Current Firestore Rules

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /notifications/{document} {
      allow create: if false;
      allow read: if resource.data.recipient == /databases/$(database)/documents/users/$(request.auth.uid);
      allow write: if resource.data.recipient == /databases/$(database)/documents/users/$(request.auth.uid);
      allow delete: if false;
    }
    function signedIn() { return request.auth != null; }
    function membership() { return get(/databases/$(database)/documents/workplace_members/$(request.auth.uid)).data; }
    function coworker(w) {
      return signedIn() && w is string && membership().active == true
        && membership().workplaceId == w && membership().role in ['employee', 'manager'];
    }
    function manager(w) { return coworker(w) && membership().role == 'manager'; }
    function surveyRole() {
      return exists(/databases/$(database)/documents/workplace_members/$(request.auth.uid))
        && membership().active == true && membership().role == 'manager' ? 'manager' : 'employee';
    }
    function validProfile(d) {
      return d.displayName is string && d.displayName.size() <= 80
        && d.jobRole is string && d.jobRole.size() <= 60
        && d.get('photoURL','') is string && d.get('photoURL','').size() <= 2048
        && d.profileComplete is bool
        && (!d.profileComplete || (d.displayName.size() > 0 && d.jobRole.size() > 0));
    }
    match /users/{document} {
      allow create: if request.auth.uid == document;
      allow read: if request.auth.uid == document;
      allow write: if request.auth.uid == document;
      allow delete: if request.auth.uid == document;
    }
    match /workplace_members/{uid} {
      allow get: if signedIn() && (request.auth.uid == uid || manager(resource.data.workplaceId));
      allow list: if manager(resource.data.workplaceId);
      allow write: if false;
    }
    match /workplaces/{id} {
      allow read: if coworker(id);
      allow write: if false;
    }
    match /workplace_invites/{id} { allow read, write: if false; }
    match /shifts/{id} {
      allow read: if coworker(resource.data.workplaceId)
        && (resource.data.assigneeUid == request.auth.uid || manager(resource.data.workplaceId));
      allow write: if false;
    }
    match /coverage_requests/{id} {
      // Missing workplaceId is deliberately denied. Legacy records are quarantined in place.
      // Every active member is eligible for coverage; profile job titles are descriptive.
      allow read: if coworker(resource.data.workplaceId);
      allow write: if false;
    }
    match /nps_responses/{uid} {
      allow get: if signedIn() && request.auth.uid == uid;
      allow create, update: if signedIn() && request.auth.uid == uid
        && request.resource.data.keys().hasOnly(['user_id','score','role','timestamp'])
        && request.resource.data.user_id == uid
        && request.resource.data.score is int && request.resource.data.score >= 0 && request.resource.data.score <= 10
        && request.resource.data.role == surveyRole()
        && request.resource.data.timestamp == request.time;
    }
    // Preserve the current unrelated-collection policy. Never let it overlap
    // with the server-owned workplace records or protected profiles/metrics.
    match /{collection}/{document=**} {
      allow read, write: if !(collection in ['users', 'coverage_requests', 'nps_responses',
          'workplace_members', 'workplaces', 'workplace_invites', 'shifts'])
        && ((signedIn() && request.auth.token.get('email', '').matches('firebase@flutterflow.io'))
          || request.time < timestamp.date(2026, 11, 22));
    }
  }
}
```

### Storage Rules

```js
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read, write: if false;
    }
    match /users/{userId}/{allPaths=**} {
      allow read: if true;
      allow write: if request.auth.uid == userId;
    }
  }
}
```

- Everything is blocked by default.
- Files under `users/{userId}/` (profile photos) are publicly readable, so photos load from their URLs.
- Only the owner can upload to their own folder. The app also limits photos to 5 MB and jpg, png, gif, or webp.

## Push Notifications

**Service:** Firebase Cloud Messaging, set up through FlutterFlow push notifications.

- When MyShifts opens, the app asks for notification permission and saves the device token with `addFcmToken`.
- The notification functions write one `notifications` document per recipient (the in-app list) and queue one push in `ff_push_notifications` for users who haven't turned pushes off.
- Tapping a push opens **RequestStatus** for that request.
- Users turn pushes on or off with the switch on the Profile page (`users.notificationsEnabled`). In-app notifications still appear either way.

## Metrics/Analytics

**Service:** Firebase Analytics, enabled in FlutterFlow under **Settings > Integrations > Google Analytics**.

| Metric | Backend service | Data |
|---|---|---|
| NPS | Cloud Firestore + Analytics | `nps_responses`, `nps_submitted` |
| Daily Active Users | Firebase Analytics | `session_start`, `user_engagement` |
| New User Signups per Week | Firebase Authentication + Analytics | Account creation dates, `sign_up` |
| 7-Day Retention | Firebase Analytics retention report | `first_open` and engagement events |
| Request Coverage CTR | Firebase Analytics | RequestCoverage `screen_view`, `request_coverage_clicked` |
| Coverage Requests per Week | Cloud Firestore + Analytics | `coverage_requests.createdAt`, `coverage_requested` |

Details are on the [Metrics](Metrics) page.

## A/B Testing

**Service:** Firebase A/B Testing (with Remote Config)

| Test | User Story | Control (A) | Variant (B) | Goal metric | Status |
|---|---|---|---|---|---|
| Sign up button wording | US1 | "Create Account" | "Sign Up" | `sign_up` (New User Signups) | Running on Web (23 users) and Android (11 users) since Nov 4, 2026; not statistically significant yet |

**Setting up a test:** Firebase Console > A/B Testing > Create experiment > Remote Config. Pick the parameter, set a 50/50 split, and choose the goal metric.

Full hypotheses: [ABTEST.md](https://github.com/dcdjr/ShiftCover/blob/main/docs/ABTEST.md)

## Remote Configuration

**Service:** Firebase Remote Config, set in FlutterFlow under **Settings > Integrations > Remote Config**.

| Parameter | Type | Default | Controls |
|---|---|---|---|
| `cta_text` | String | `Create Account` | Label on the Signup page's main button |

- **Fetch timeout:** 1 minute
- **Minimum fetch interval:** 1 hour (users see a new value within an hour of publishing)
- After the A/B test, publish the winning text as the new default in the Firebase Console. No app update is needed.

## Environments

| Environment | Firebase project | `debugMode` | Use |
|---|---|---|---|
| Development | ShiftCover-Dev | `true` | Testing new features without touching real data. Created for this setup; stays empty in CSC 305 |
| Production | ShiftCover (`shift-cover-t2hgk4`) | `false` | The live app, its data, and all deployed services |

Environments are set in **FlutterFlow > Settings > Dev Environments**.

## Monetization

**Service:** Google AdMob, set in **FlutterFlow > Settings > Integrations > AdMob**.

| Setting | Value |
|---|---|
| Android App ID | `ca-app-pub-1276283021197334~6922222178` |
| Banner ad unit | `ca-app-pub-1276283021197334/2492022576` (MyShifts, above the bottom navigation) |
| Show Test Ads | On |

A Premium workplace subscription is planned (Product Backlog).

## Testing and Distribution

| Service | Use in ShiftCover |
|---|---|
| **FlutterFlow Test Pilot** | Automated tests, one Test Group per user story |
| **Firebase Test Lab** | Robo Tests on real and virtual Android devices |
| **Google Play Console** | Testing tracks for the alpha and beta releases (package `edu.uri.csc305.f26t12`) |

## Other Services

| Service | Use in ShiftCover |
|---|---|
| **Firebase Storage** | Profile photos at `users/{uid}/uploads/…` |
| **Firebase Performance** | Package is included but not used in app code |
| **Crashlytics, App Check, payments, maps, search** | Not used |
| **GitHub** | Source of docs, Issues, Project board, and this Wiki |

## Screenshots

<!-- PLACEHOLDER: add screenshots of the Firebase Console (project overview, Authentication users, Remote Config, A/B Testing) -->
![Firebase project overview](images/firebase-overview.png)
![Remote Config and A/B test](images/firebase-ab-test.png)
