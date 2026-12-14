# D. Database Schema
 
## Purpose
 
This page documents ShiftCover's Cloud Firestore database: its collections, the fields in each document, and how the collections relate.
 
## Database Diagram
 
```mermaid
erDiagram
    users ||--o| workplace_members : "has membership (uid)"
    workplaces ||--o{ workplace_members : "has members (workplaceId)"
    workplaces ||--o{ shifts : "schedules (workplaceId)"
    workplaces ||--o{ coverage_requests : "contains (workplaceId)"
    users ||--o{ shifts : "assigned (assigneeUid)"
    shifts ||--o{ coverage_requests : "covered by (shiftId)"
    users ||--o{ coverage_requests : "requests / claims / reviews"
    users ||--o{ notifications : "receives (recipient)"
    coverage_requests ||--o{ notifications : "about (requestId)"
    users ||--o| nps_responses : "answers (user_id)"
 
    users {
        string uid PK
        string email
        string displayName
        string photoURL
        string jobRole
        boolean profileComplete
        boolean notificationsEnabled
        datetime created_time
    }
    workplaces {
        string id PK
        string name
    }
    workplace_members {
        string uid PK
        string workplaceId FK
        string role
        boolean active
        string jobRole
    }
    shifts {
        string id PK
        string workplaceId FK
        string assigneeUid FK
        string assigneeName
        string jobRole
        timestamp startAt
        timestamp endAt
        string status
        string activeRequestId FK
    }
    coverage_requests {
        string id PK
        string workplaceId FK
        string shiftId FK
        string requesterUid FK
        string jobRole
        timestamp startAt
        timestamp endAt
        string status
        string claimedByUid FK
        string reviewedByUid FK
        timestamp createdAt
    }
    notifications {
        string id PK
        reference recipient FK
        string type
        string title
        string body
        string requestId FK
        boolean read
        timestamp createdAt
    }
    nps_responses {
        string user_id PK
        number score
        string role
        timestamp timestamp
    }
```
 
## Collections and Documents
 
| Collection | Document ID | One document represents | Written by |
|---|---|---|---|
| `users` | Firebase Auth `uid` | One registered user | `shiftCoverAuthFlow`, `PushNotificationsSwitch` |
| `workplaces` | Auto ID | One workplace (team) | `shiftCoverWorkplace` Cloud Function |
| `workplace_members` | User's `uid` | One user's membership and role in a workplace | `shiftCoverWorkplace` |
| `shifts` | Auto ID | One shift assigned to one employee | `shiftCoverWorkplace` |
| `coverage_requests` | Auto ID | One request to cover a shift | `shiftCoverWorkplace`; warning flags by `coverageTimeChecks` |
| `notifications` | `{event}_{uid}` | One in-app notification for one user | `onCoverageRequestWrite`, `coverageTimeChecks`; `read` by the user |
| `nps_responses` | User's `uid` | One user's latest NPS answer | `NpsSurveyButton` |
| `workplace_invites` | Auto ID | One single-use invite code (expires in 7 days) | `shiftCoverWorkplace` only. The app can't read it |
| `users/{uid}/fcm_tokens` | Auto ID | One device token for push notifications | FlutterFlow (`addFcmToken`) |
| `ff_push_notifications` | Auto ID | One queued push notification | Notification functions; sent by FlutterFlow's `sendPushNotificationsTrigger` |
 
- Collections link by **uid and ID strings**, except `notifications.recipient`, which is a document reference to `users/{uid}`.
- The app reads data in real time but never writes workplace, shift, or request data directly. Every change goes through the `shiftCoverWorkplace` callable function, which checks membership and role first.
- Each user belongs to at most one workplace, because the `workplace_members` document ID is the user's `uid`.
 
## Fields and Data Types
 
### `users`
 
| Field | Type | Set by | Description |
|---|---|---|---|
| `uid` | String | `shiftCoverAuthFlow` | Firebase Auth user ID (same as the document ID) |
| `email` | String | `shiftCoverAuthFlow` | Login email |
| `displayName` | String | ProfileSetup, Profile | Name shown to coworkers |
| `photoURL` | String | Photo upload | Download URL of the profile photo in Firebase Storage |
| `jobRole` | String | ProfileSetup, Profile | Job title (Server, Bartender, Host, Cook, Manager). Describes the work only; it does not grant manager access |
| `profileComplete` | Boolean | `false` on creation, `true` after Complete Setup | Decides whether the user is sent to ProfileSetup |
| `notificationsEnabled` | Boolean | `PushNotificationsSwitch` | `false` stops push notifications. In-app notifications are still created |
| `created_time` | DateTime | `shiftCoverAuthFlow` | Account creation time |
| `role`, `companyID`, `phone_number`, `workplaceConnection` | String | Not used | Older fields from before workplaces were built |
 
### `workplaces`
 
| Field | Type | Description |
|---|---|---|
| `name` | String | Workplace name, entered by the manager who creates it |
 
### `workplace_members`
 
| Field | Type | Description |
|---|---|---|
| `uid` | String | The member's uid (same as the document ID) |
| `workplaceId` | String | The workplace the user belongs to |
| `role` | String | `employee` or `manager`. Controls manager access across the app |
| `active` | Boolean | `false` removes access without deleting the record |
| `jobRole` | String | Job title used to match shifts and notifications |
 
### `shifts`
 
| Field | Type | Description |
|---|---|---|
| `workplaceId` | String | Workplace the shift belongs to |
| `assigneeUid`, `assigneeName` | String | Employee currently responsible for the shift |
| `originalAssigneeUid`, `originalAssigneeName` | String | Employee first assigned, kept after coverage is approved |
| `jobRole` | String | Job title for the shift |
| `startAt`, `endAt` | Timestamp | Shift start and end |
| `status` | String | `canceled` when a manager cancels it. Past or canceled shifts show under History |
| `activeRequestId` | String | Coverage request in progress for this shift, if any |
| `lastCoverageRequestId` | String | Most recent coverage request for this shift |
| `canceledAt`, `canceledByName`, `cancellationReason` | Timestamp, String, String | Set when a manager cancels the shift |
 
### `coverage_requests`
 
| Field | Type | Set when | Description |
|---|---|---|---|
| `workplaceId` | String | Posted | Workplace the request belongs to. Only its members can see it |
| `shiftId` | String | Posted | The assigned shift that needs coverage |
| `requesterUid`, `requesterName` | String | Posted | Employee who needs coverage |
| `jobRole` | String | Posted | Job role for the shift |
| `startAt`, `endAt` | Timestamp | Posted | Shift start and end, copied from the shift |
| `note` | String | Posted | Message to coworkers, up to 1000 characters |
| `status` | String | Every change | `open`, `pending_approval`, `approved`, `rejected`, or `withdrawn` |
| `createdAt` | Timestamp (server) | Posted | Used for ordering and weekly counts |
| `claimedByUid`, `claimedByName`, `claimedAt` | String, String, Timestamp | Claimed | Coworker who claimed it |
| `reviewedByUid`, `reviewedByName`, `reviewedAt` | String, String, Timestamp | Approved or rejected | Manager who reviewed it |
| `withdrawnAt` | Timestamp | Withdrawn | When the requester withdrew it |
| `warned24h`, `warned2h`, `approvalReminderSent`, `reminderSent` | Boolean | `coverageTimeChecks` | Make sure each warning is sent only once |
 
A request whose shift has already started shows as **Expired** in the app. That label is calculated in the app and is not stored as a status.
 
### `notifications`
 
| Field | Type | Description |
|---|---|---|
| `recipient` | Reference | `users/{uid}` of the person who gets it |
| `type` | String | `shift_posted`, `shift_claimed`, `claim_pending`, `request_approved`, `request_rejected`, `request_cancelled`, `unclaimed_warning`, or `shift_reminder` |
| `title`, `body` | String | Text shown in the app and in the push notification |
| `requestId`, `requestRef` | String, Reference | The coverage request it is about. Tapping it opens RequestStatus |
| `read` | Boolean | `false` until opened or marked read |
| `createdAt` | Timestamp (server) | Used to sort newest first |
 
### `nps_responses`
 
| Field | Type | Description |
|---|---|---|
| `user_id` | String | The user's uid (same as the document ID) |
| `score` | Number | 0-10 answer to "How likely are you to recommend ShiftCover?" |
| `role` | String | `employee` or `manager` at the time of the answer |
| `timestamp` | Timestamp (server) | When the answer was saved |
 
### Status Lifecycle
 
```mermaid
stateDiagram-v2
    [*] --> open: Employee requests coverage
    open --> pending_approval: Coworker claims shift
    open --> withdrawn: Requester withdraws
    pending_approval --> approved: Manager approves (shift moves to claimer)
    pending_approval --> rejected: Manager rejects (original employee keeps shift)
    approved --> [*]
    rejected --> [*]
    withdrawn --> [*]
```
 
### Relationships
 
- One **workplace** has many members, shifts, and coverage requests.
- One **user** has at most one workplace membership.
- One **shift** can have many coverage requests over time, but only one active at a time (`activeRequestId`).
- One **coverage request** can create many notifications, one per recipient per event.
- Names are copied into shifts and requests so lists don't need to read `users` for every card.
 
### Indexes
 
| Collection | Fields | Used by |
|---|---|---|
| `notifications` | `recipient` ascending, `createdAt` descending | Notifications page |
 
Other queries filter by `workplaceId` plus `status` or `assigneeUid`. Firestore shows a link to create any missing composite index in the error message.
 
## JSON Schema
 
Following the 305Soft standard, the main collections are defined in JSON Schema (draft 2020-12). Timestamps are written as ISO 8601 date-time strings.
 
### `workplace_members`
 
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "shiftcover/workplace_members",
  "title": "WorkplaceMember",
  "type": "object",
  "properties": {
    "uid": { "type": "string" },
    "workplaceId": { "type": "string" },
    "role": { "type": "string", "enum": ["employee", "manager"] },
    "active": { "type": "boolean" },
    "jobRole": { "type": "string" }
  },
  "required": ["uid", "workplaceId", "role", "active"]
}
```
 
### `shifts`
 
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "shiftcover/shifts",
  "title": "Shift",
  "type": "object",
  "properties": {
    "workplaceId": { "type": "string" },
    "assigneeUid": { "type": "string" },
    "assigneeName": { "type": "string" },
    "originalAssigneeUid": { "type": "string" },
    "originalAssigneeName": { "type": "string" },
    "jobRole": { "type": "string" },
    "startAt": { "type": "string", "format": "date-time" },
    "endAt": { "type": "string", "format": "date-time" },
    "status": { "type": "string" },
    "activeRequestId": { "type": ["string", "null"] },
    "lastCoverageRequestId": { "type": "string" },
    "canceledAt": { "type": "string", "format": "date-time" },
    "canceledByName": { "type": "string" },
    "cancellationReason": { "type": "string" }
  },
  "required": ["workplaceId", "assigneeUid", "jobRole", "startAt", "endAt"]
}
```
 
### `coverage_requests`
 
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "shiftcover/coverage_requests",
  "title": "CoverageRequest",
  "type": "object",
  "properties": {
    "workplaceId": { "type": "string" },
    "shiftId": { "type": "string" },
    "requesterUid": { "type": "string" },
    "requesterName": { "type": "string", "minLength": 1 },
    "jobRole": { "type": "string" },
    "startAt": { "type": "string", "format": "date-time" },
    "endAt": { "type": "string", "format": "date-time" },
    "note": { "type": "string", "maxLength": 1000 },
    "status": { "type": "string", "enum": ["open", "pending_approval", "approved", "rejected", "withdrawn"] },
    "createdAt": { "type": "string", "format": "date-time" },
    "claimedByUid": { "type": "string" },
    "claimedByName": { "type": "string" },
    "claimedAt": { "type": "string", "format": "date-time" },
    "reviewedByUid": { "type": "string" },
    "reviewedByName": { "type": "string" },
    "reviewedAt": { "type": "string", "format": "date-time" },
    "withdrawnAt": { "type": "string", "format": "date-time" },
    "warned24h": { "type": "boolean" },
    "warned2h": { "type": "boolean" },
    "approvalReminderSent": { "type": "boolean" },
    "reminderSent": { "type": "boolean" }
  },
  "required": ["workplaceId", "shiftId", "requesterUid", "requesterName", "jobRole", "startAt", "endAt", "status", "createdAt"]
}
```
 
### `notifications`
 
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "shiftcover/notifications",
  "title": "Notification",
  "type": "object",
  "properties": {
    "recipient": { "type": "string", "description": "Path users/{uid}" },
    "type": { "type": "string", "enum": ["shift_posted", "shift_claimed", "claim_pending", "request_approved", "request_rejected", "request_cancelled", "unclaimed_warning", "shift_reminder"] },
    "title": { "type": "string" },
    "body": { "type": "string" },
    "requestId": { "type": "string" },
    "read": { "type": "boolean", "default": false },
    "createdAt": { "type": "string", "format": "date-time" }
  },
  "required": ["recipient", "type", "title", "body", "requestId", "read", "createdAt"]
}
```
 
### `nps_responses`
 
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "shiftcover/nps_responses",
  "title": "NpsResponse",
  "type": "object",
  "properties": {
    "user_id": { "type": "string" },
    "score": { "type": "integer", "minimum": 0, "maximum": 10 },
    "role": { "type": "string", "enum": ["employee", "manager"] },
    "timestamp": { "type": "string", "format": "date-time" }
  },
  "required": ["user_id", "score", "role", "timestamp"]
}
```
 
## Screenshots
 
<!-- PLACEHOLDER: add a screenshot of the Firestore Data tab showing the collections -->
![Firestore collections](images/firestore-collections.png)
 