# F. API Documentation

## Purpose

This page documents the APIs ShiftCover uses: the Firebase APIs called through the Firebase SDKs, the app's own custom code interfaces, and its Cloud Function.

ShiftCover has **no REST or GraphQL APIs** configured in FlutterFlow (0 endpoints, 0 API groups). All backend calls go through the Firebase SDKs.

## API Endpoints

### Firebase APIs (called through the SDK)

| SDK call | REST equivalent | Method | Used by | Purpose |
|---|---|---|---|---|
| `createUserWithEmailAndPassword` | `identitytoolkit.googleapis.com/v1/accounts:signUp` | POST | `shiftCoverAuthFlow('signup')` | Create an account |
| `signInWithEmailAndPassword` | `identitytoolkit.googleapis.com/v1/accounts:signInWithPassword` | POST | `shiftCoverAuthFlow('login')` | Log in |
| `sendPasswordResetEmail` | `identitytoolkit.googleapis.com/v1/accounts:sendOobCode` | POST | `shiftCoverAuthFlow('reset')` | Send a password reset email |
| `signOut` | Local only | n/a | `shiftCoverAuthFlow('logout')` | Log out |
| Firestore get / set / update / transaction / snapshots | `firestore.googleapis.com/v1/projects/shift-cover-t2hgk4/databases/(default)/documents/...` | GET / POST / PATCH / streaming | Custom action and widgets | Read and write `users` and `coverage_requests` |
| Storage `putFile` / `getDownloadURL` | `firebasestorage.googleapis.com/v0/b/{bucket}/o` | POST / GET | `shiftCoverAuthFlow('photo')` | Upload and link profile photos |
| Remote Config `fetchAndActivate` | `firebaseremoteconfig.googleapis.com/v1/projects/{project}/namespaces/firebase:fetch` | POST | App startup | Load `cta_text` |
| Analytics `logEvent` | Handled by the SDK | n/a | FlutterFlow actions | Automatic events |

The app never calls these URLs directly. The SDKs build each request, attach the user's ID token, and parse the response.

### Internal API: `shiftCoverAuthFlow` Custom Action

All auth and profile work goes through one custom action. The `operation` argument picks what it does.

| Operation | Called from | Inputs used | What it does | Navigates to |
|---|---|---|---|---|
| `signup` | Signup CTA button | `email`, `password`, `confirmation` | Validates (8+ characters, includes a number, passwords match), creates the account, creates `users/{uid}` | HomePage or ProfileSetup |
| `login` | Login "Log In" | `email`, `password` | Validates, signs in, creates `users/{uid}` if missing | HomePage or ProfileSetup |
| `reset` | Login "Forgot password?" | `email` | Sends a reset email and shows a snackbar | Stays on Login |
| `logout` | HomePage, Profile | none | Signs out | Login |
| `home` | HomePage on load | none | Checks `profileComplete` | ProfileSetup if incomplete |
| `profile` | Profile on load | none | Checks `profileComplete` | ProfileSetup if incomplete |
| `setup` | ProfileSetup on load | none | Loads the profile | None |
| `saveSetup` | ProfileSetup "Complete Setup" | `displayName`, `jobRole` | Saves name and job role, sets `profileComplete: true` | HomePage |
| `saveProfile` | Profile "Save Changes" | `displayName`, `jobRole` | Updates name and job title | None |
| `photo` | Camera button / avatar | none | Picks an image, uploads to Storage, saves `photoURL` | None |

**Signature**

```dart
Future shiftCoverAuthFlow(
  BuildContext context,
  String operation,     // signup | login | reset | logout | home | profile | setup | saveSetup | saveProfile | photo
  String? email,
  String? password,
  String? confirmation,
  String? displayName,
  String? jobRole,
)
```

### Internal API: Coverage Custom Widgets

| Widget | Parameter | Firestore operation |
|---|---|---|
| `CoverageRequestForm` | none | Reads `users/{uid}`, then creates a `coverage_requests` document in a transaction |
| `CoverageRequestFeed` | `mode`: `open` (default) | Stream: `status == 'open'`, ordered by `createdAt` desc |
| | `mode`: `mine` | Stream: `requesterUid == uid` OR `claimedByUid == uid`, ordered by `createdAt` desc |
| | `mode`: `manager` | Stream: `status == 'pending_approval'`, ordered by `createdAt` desc (manager claim required) |
| | `mode`: `status` | Stream of one document by the page's `requestId` query parameter |
| `CoverageNavigation` | `activeTab` | None. Reads the `manager` claim from the ID token |

### Cloud Function

| Function | Trigger | Purpose |
|---|---|---|
| `onUserDeleted` | Firebase Auth `onDelete` | Deletes `users/{uid}` when an account is deleted |

There are no HTTP or callable Cloud Functions.

## Request and Response Formats

### Create a Coverage Request

**Input** (from `CoverageRequestForm`)

| Field | Rule |
|---|---|
| Date, start time, end time | Required. Start must be in the future. End before start means next day |
| Job role | Required |
| Note | Optional, up to 1000 characters |
| User | Must have a `displayName` |

**Document written to `coverage_requests`**

```json
{
  "requesterUid": "aB3dE5fG7hI9",
  "requesterName": "Jordan Smith",
  "jobRole": "Server",
  "startAt": "2026-11-08T21:00:00Z",
  "endAt": "2026-11-09T03:00:00Z",
  "note": "Family event, can anyone take this?",
  "status": "open",
  "createdAt": "2026-11-03T14:30:00Z"
}
```

**Result:** the app navigates to `/requestStatus?requestId=<new document ID>`.

### Claim a Request (transaction update)

```json
{
  "status": "pending_approval",
  "claimedByUid": "kL2mN4oP6qR8",
  "claimedByName": "Taylor Reed",
  "claimedAt": "2026-11-03T16:05:00Z"
}
```

Blocked if the request is the user's own, isn't `open`, or the shift has already started.

### Approve or Reject (transaction update)

```json
{
  "status": "approved",
  "reviewedByUid": "sT1uV3wX5yZ7",
  "reviewedByName": "Morgan Lee",
  "reviewedAt": "2026-11-03T18:20:00Z"
}
```

Only allowed on requests in `pending_approval`. `status` is `approved` or `rejected`.

### Request and response schema

The JSON Schema for both collections is on the [Database Schema](Database-Schema#json-schema) page.

### Sign Up (Firebase Auth)

**Request**

```json
{ "email": "employee@example.com", "password": "shift2026", "returnSecureToken": true }
```

**Response (success)**

```json
{ "idToken": "<JWT>", "email": "employee@example.com", "refreshToken": "<token>", "expiresIn": "3600", "localId": "<uid>" }
```

Errors such as `EMAIL_EXISTS` or `INVALID_EMAIL` are shown to the user as a snackbar by `shiftCoverAuthFlow`.

## Authentication

| Mechanism | Used for | How it is managed |
|---|---|---|
| **Firebase ID token (JWT)** | Every Firestore and Storage call | Issued at login and refreshed automatically by the SDK |
| **`manager` custom claim** | Showing the Approvals tab and the manager feed | Read from the ID token (`manager == true`). Custom claims can only be set server-side with the Firebase Admin SDK; the app has no function that sets them yet |
| **Firebase API key** | Identifies the project to Google APIs | Stored in the FlutterFlow-generated Firebase config. It is not a secret. Access is controlled by Security Rules |
| **Service account** | `onUserDeleted` Cloud Function | Provided automatically by the Cloud Functions runtime. No key files are committed |

**Team rules**

- Never commit service account JSON files or private keys to GitHub.
- Restrict the API key in **Google Cloud Console > APIs & Services > Credentials**.
- Data access is enforced by Firestore and Storage Security Rules (see [Backend Services](Backend-Services#database-security)).
