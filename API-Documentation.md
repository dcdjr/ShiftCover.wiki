# F. API Documentation

## Purpose

This page documents the APIs ShiftCover uses: the Firebase APIs called through the Firebase SDKs, the app's Cloud Functions, and its own custom code interfaces.

ShiftCover has **no REST or GraphQL APIs** configured in FlutterFlow (0 endpoints, 0 API groups). All backend calls go through the Firebase SDKs or Firebase callable functions.

## API Endpoints

### Firebase APIs (called through the SDK)

| SDK call | REST equivalent | Method | Used by | Purpose |
|---|---|---|---|---|
| `createUserWithEmailAndPassword` | `identitytoolkit.googleapis.com/v1/accounts:signUp` | POST | `shiftCoverAuthFlow('signup')` | Create an account |
| `signInWithEmailAndPassword` | `identitytoolkit.googleapis.com/v1/accounts:signInWithPassword` | POST | `shiftCoverAuthFlow('login')` | Log in |
| `sendPasswordResetEmail` | `identitytoolkit.googleapis.com/v1/accounts:sendOobCode` | POST | `shiftCoverAuthFlow('reset')` | Send a password reset email |
| `signOut` | Local only | n/a | `shiftCoverAuthFlow('logout')` | Log out |
| `httpsCallable(...).call()` | `https://us-central1-shift-cover-t2hgk4.cloudfunctions.net/{name}` | POST | Custom widgets | Call `shiftCoverWorkplace` and `shiftCoverRecommendations` |
| Firestore get / set / update / snapshots | `firestore.googleapis.com/v1/projects/shift-cover-t2hgk4/databases/(default)/documents/...` | GET / POST / PATCH / streaming | Custom actions and widgets | Real-time reads; writes to `users`, `notifications.read`, and `nps_responses` |
| Storage `putFile` / `getDownloadURL` | `firebasestorage.googleapis.com/v0/b/{bucket}/o` | POST / GET | `shiftCoverAuthFlow('photo')` | Upload and link profile photos |
| Cloud Messaging `getToken` | Handled by the SDK | n/a | FlutterFlow push setup | Register the device for push notifications |
| Remote Config `fetchAndActivate` | `firebaseremoteconfig.googleapis.com/v1/projects/{project}/namespaces/firebase:fetch` | POST | App startup | Load `cta_text` |
| Analytics `logEvent` | Handled by the SDK | n/a | Pages and custom code | Automatic and custom events |

The app never calls these URLs directly. The SDKs build each request, attach the user's ID token, and parse the response.

### Cloud Functions

| Function | Type | Trigger | Purpose |
|---|---|---|---|
| `shiftCoverWorkplace` | Callable (HTTPS) | Called by the app | Every workplace, shift, and coverage request change. Checks the caller's membership and role first |
| `shiftCoverRecommendations` | Callable (HTTPS) | Called by the app | **Not deployed yet (US5).** Will rank coworkers who could cover a shift, with AI-assisted explanations |
| `onCoverageRequestWrite` | Firestore trigger | `coverage_requests/{requestId}` written | Creates notifications and queues pushes when a request is posted, claimed, approved, rejected, or withdrawn |
| `coverageTimeChecks` | Scheduled | Every 15 minutes | Warns about unclaimed shifts (24 hours and 2 hours before), reminds managers about pending approvals, and reminds the covering employee on the shift day |
| `addFcmToken` | Callable (FlutterFlow) | Called by the app | Saves a device's push token to `users/{uid}/fcm_tokens` |
| `sendPushNotificationsTrigger` | Firestore trigger (FlutterFlow) | `ff_push_notifications` document created | Sends the queued push through Firebase Cloud Messaging |
| `onUserDeleted` | Auth trigger | Account deleted | Deletes the user's `users/{uid}` document |

### `shiftCoverWorkplace` Operations

The `operation` field picks the action. Every call needs a signed-in user.

| Operation | Called from | Inputs | Who can call it | Result |
|---|---|---|---|---|
| `createWorkplace` | MyShifts | `name` | A user with no workplace | Creates the workplace and makes the caller its manager |
| `joinWorkplace` | MyShifts | `code` | A user with an invite code | Adds the caller with the role on the invite. Returns `role` |
| `invite` | MyShifts **Invite coworker** | `role` (`employee` or `manager`) | Managers | Returns a single-use `code` that expires in seven days |
| `assignShift` | MyShifts **Assign shift** | `id`, `assigneeUid`, `jobRole`, `startAt`, `endAt` (milliseconds) | Managers | Creates a shift for an employee in the workplace |
| `cancelShift` | MyShifts shift details | `shiftId`, `reason` | Managers | Marks the shift `canceled` |
| `requestCoverage` | RequestCoverage | `id`, `shiftId`, `note`, `targetUid` (optional) | The assigned employee | Creates an `open` request. Returns `created` and `requestId` |
| `claim` | OpenShifts | `requestId` | Coworkers in the same workplace | Moves the request to `pending_approval` |
| `approve` | ManagerApprovals | `requestId` | Managers | Moves the request to `approved` and the shift to the claimer |
| `reject` | ManagerApprovals | `requestId` | Managers | Moves the request to `rejected`. The original employee keeps the shift |
| `withdraw` | RequestStatus | `requestId` | The requester | Moves an `open` request to `withdrawn` |

The `id` on `assignShift` and `requestCoverage` is generated by the app so that a retried call doesn't create a duplicate.

### `shiftCoverRecommendations`

**Status:** planned for US5 and not deployed yet. The app already calls it, and when the call fails with `not-found` it shows "Recommendations are not configured yet. You can still post a request to your workplace." The interface below is what the app expects.

| | |
|---|---|
| **Input** | `shiftId` |
| **Output** | `candidates`: list of `{ uid, displayName, explanation, scheduledMinutes }`, and `explanationSource` |
| **How it ranks** | Workplace membership, recorded qualifications, availability, scheduling conflicts, and hours already scheduled in the 7 days from the shift |
| **`explanationSource`** | `ai_assisted` when AI wrote the explanations; otherwise the ranking still works and the app shows "AI explanations unavailable" |

Nothing is sent to coworkers until the user taps **Request coverage**.

### Internal API: Custom Actions

**`shiftCoverAuthFlow`** handles all auth and profile work. The `operation` argument picks what it does.

| Operation | Called from | Inputs used | What it does |
|---|---|---|---|
| `signup` | Signup CTA button | `email`, `password`, `confirmation` | Validates (8+ characters, includes a number, passwords match), creates the account and `users/{uid}`, logs `sign_up` |
| `login` | Login "Log In" | `email`, `password` | Validates, signs in, creates `users/{uid}` if missing |
| `reset` | Login "Forgot password?" | `email` | Sends a reset email |
| `logout` | Profile | none | Signs out and returns to Login |
| `home`, `profile`, `setup` | Page loads | none | Loads the profile and sends incomplete profiles to ProfileSetup |
| `saveSetup` | ProfileSetup "Complete Setup" | `displayName`, `jobRole` | Saves the profile and sets `profileComplete: true` |
| `saveProfile` | Profile "Save changes" | `displayName`, `jobRole` | Updates name and job title |
| `photo` | Avatar | none | Picks an image, uploads it to Storage, saves `photoURL` |

```dart
Future shiftCoverAuthFlow(
  BuildContext context,
  String operation,
  String? email,
  String? password,
  String? confirmation,
  String? displayName,
  String? jobRole,
)
```

| Other action | Inputs | What it does |
|---|---|---|
| `markAllNotificationsRead` | none | Sets `read: true` on the user's unread notifications |
| `closeCoveragePage` | none | Goes back, or to MyShifts if there is nowhere to go back to |

## Request and Response Formats

### Request Coverage

**Call**

```json
{
  "operation": "requestCoverage",
  "id": "f3a9c2e1-7b4d-4c8a-9e21-5d6f7a8b9c01",
  "shiftId": "Qx7pL2mN9rT4",
  "note": "Family event, can anyone take this?",
  "targetUid": null
}
```

**Response**

```json
{ "created": true, "requestId": "aB3dE5fG7hI9" }
```

**Document created in `coverage_requests`**

```json
{
  "workplaceId": "wK8sP1qR3tV5",
  "shiftId": "Qx7pL2mN9rT4",
  "requesterUid": "uA1bC2dE3fG4",
  "requesterName": "Jordan Smith",
  "jobRole": "Server",
  "startAt": "2026-12-18T21:00:00Z",
  "endAt": "2026-12-19T03:00:00Z",
  "note": "Family event, can anyone take this?",
  "status": "open",
  "createdAt": "2026-12-14T14:30:00Z"
}
```

### Claim, Approve, Reject, Withdraw

**Call**

```json
{ "operation": "claim", "requestId": "aB3dE5fG7hI9" }
```

**Fields set on the request**

| Operation | New `status` | Other fields |
|---|---|---|
| `claim` | `pending_approval` | `claimedByUid`, `claimedByName`, `claimedAt` |
| `approve` | `approved` | `reviewedByUid`, `reviewedByName`, `reviewedAt`; the shift's `assigneeUid` becomes the claimer |
| `reject` | `rejected` | `reviewedByUid`, `reviewedByName`, `reviewedAt` |
| `withdraw` | `withdrawn` | `withdrawnAt` |

### Notification Created by `onCoverageRequestWrite`

```json
{
  "recipient": "users/uA1bC2dE3fG4",
  "type": "shift_claimed",
  "title": "Your shift was claimed",
  "body": "Taylor Reed claimed your Fri, Dec 18 shift. Waiting for manager approval.",
  "requestId": "aB3dE5fG7hI9",
  "read": false,
  "createdAt": "2026-12-14T16:05:00Z"
}
```

### Errors

Callable functions return Firebase error codes, which the app turns into messages:

| Code | Message shown |
|---|---|
| `unauthenticated` | "Your session has expired. Sign in again to continue." |
| `permission-denied`, `failed-precondition`, `not-found` | The function's own message, for example when a request can no longer be claimed |
| `unavailable`, `deadline-exceeded` | "The server did not confirm the change. Check your connection and retry." |
| `internal`, `unknown` | "The server could not complete the change. Try again or contact your manager." |

The JSON Schema for each collection is on the [Database Schema](Database-Schema#json-schema) page.

## Authentication

| Mechanism | Used for | How it is managed |
|---|---|---|
| **Firebase ID token (JWT)** | Every Firestore, Storage, and Cloud Functions call | Issued at login and refreshed automatically by the SDK. Callable functions read the caller's uid from it |
| **Workplace role** | Manager-only actions and the Approvals tab | `workplace_members/{uid}.role`, checked in the app and again in `shiftCoverWorkplace` |
| **Firebase API key** | Identifies the project to Google APIs | Stored in the FlutterFlow-generated Firebase config. It is not a secret. Access is controlled by Security Rules and the functions |
| **Service account** | Cloud Functions | Provided automatically by the Cloud Functions runtime. No key files are committed |

**Team rules**

- Never commit service account JSON files or private keys to GitHub.
- Restrict the API key in **Google Cloud Console > APIs & Services > Credentials**.
- Data access is enforced by Firestore and Storage Security Rules and by the callable functions (see [Backend Services](Backend-Services#database-security)).

## Screenshots

<!-- PLACEHOLDER: add a screenshot of Firebase Console > Functions showing the deployed functions -->
![Deployed Cloud Functions](images/firebase-functions.png)
