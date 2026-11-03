# D. Database Schema

## Purpose

This page documents ShiftCover's Cloud Firestore database: its collections, the fields in each document, and how the collections relate.

## Database Diagram

```mermaid
erDiagram
    users ||--o{ coverage_requests : "requests (requesterUid)"
    users ||--o{ coverage_requests : "claims (claimedByUid)"
    users ||--o{ coverage_requests : "reviews (reviewedByUid)"

    users {
        string uid PK
        string email
        string displayName
        string photoURL
        string companyID
        string role
        string jobRole
        boolean profileComplete
        datetime created_time
        string phone_number
        string workplaceConnection
    }
    coverage_requests {
        string id PK
        string requesterUid FK
        string requesterName
        string jobRole
        timestamp startAt
        timestamp endAt
        string note
        string status
        timestamp createdAt
        string claimedByUid FK
        string claimedByName
        timestamp claimedAt
        string reviewedByUid FK
        string reviewedByName
        timestamp reviewedAt
    }
```

## Collections and Documents

| Collection | Document ID | One document represents | Defined in FlutterFlow schema? |
|---|---|---|---|
| `users` | Firebase Auth `uid` | One registered user | Yes |
| `coverage_requests` | Auto ID | One request to cover a shift | No. Used only by custom widgets |

- There are no subcollections, enums, or data structs.
- The collections link by **uid strings**, not Firestore document references.
- `coverage_requests` is read and written only by the `CoverageRequestForm` and `CoverageRequestFeed` custom widgets. Because it isn't in the FlutterFlow schema, it doesn't appear in FlutterFlow's Firestore panel or backend query picker.

## Fields and Data Types

### `users`

| Field | Type | In schema | Set by | Description |
|---|---|---|---|---|
| `uid` | String | Yes | `shiftCoverAuthFlow` on first sign up or login | Firebase Auth user ID (same as the document ID) |
| `email` | String | Yes | `shiftCoverAuthFlow` | Login email |
| `displayName` | String | Yes | ProfileSetup, Profile | Name shown to coworkers. Required before posting a request |
| `photoURL` | Image Path (String) | Yes | Photo upload | Download URL of the profile photo in Firebase Storage |
| `companyID` | String | Yes | Not set by the app | Workplace code shown on the Profile page |
| `role` | String | Yes | `shiftCoverAuthFlow` (default `employee`) | Stored role. Manager access does **not** use this field (see below) |
| `jobRole` | String | **No** | ProfileSetup, Profile | Job title: Server, Bartender, Host, Cook, or Manager |
| `profileComplete` | Boolean | **No** | `false` on creation, `true` after Complete Setup | Decides whether the user is sent to ProfileSetup |
| `created_time` | DateTime | Yes | `shiftCoverAuthFlow` | Account creation time |
| `phone_number` | String | Yes | Not set by the app | Reserved |
| `workplaceConnection` | String | Yes | Not set by the app | Reserved for linking a user to a workplace |

`jobRole` and `profileComplete` are written by the custom action but aren't in the FlutterFlow schema. They should be added to the schema so FlutterFlow widgets can bind to them.

### `coverage_requests`

| Field | Type | Required | Set when | Description |
|---|---|---|---|---|
| `requesterUid` | String | Yes | Posted | uid of the employee who needs coverage |
| `requesterName` | String | Yes | Posted | Requester's `displayName` at posting time |
| `jobRole` | String | Yes | Posted | Job role for the shift |
| `startAt` | Timestamp | Yes | Posted | Shift start (must be in the future) |
| `endAt` | Timestamp | Yes | Posted | Shift end (next day if earlier than `startAt`) |
| `note` | String | No | Posted | Message to coworkers, up to 1000 characters |
| `status` | String | Yes | Every change | `open`, `pending_approval`, `approved`, or `rejected` |
| `createdAt` | Timestamp (server) | Yes | Posted | Server timestamp. Used for ordering and weekly counts |
| `claimedByUid` | String | No | Claimed | uid of the coworker who claimed it |
| `claimedByName` | String | No | Claimed | Claimer's display name |
| `claimedAt` | Timestamp | No | Claimed | When it was claimed |
| `reviewedByUid` | String | No | Approved or rejected | uid of the manager |
| `reviewedByName` | String | No | Approved or rejected | Manager's display name |
| `reviewedAt` | Timestamp | No | Approved or rejected | When the manager decided |

### Status Lifecycle

```mermaid
stateDiagram-v2
    [*] --> open: Employee posts request
    open --> pending_approval: Coworker claims shift
    pending_approval --> approved: Manager approves
    pending_approval --> rejected: Manager rejects
    approved --> [*]
    rejected --> [*]
```

All status changes run inside Firestore transactions so two people can't claim or review the same request at once.

### Relationships

- One **user** can post many coverage requests (`requesterUid`).
- One **user** can claim many coverage requests (`claimedByUid`).
- One **manager** can review many coverage requests (`reviewedByUid`).
- Names are copied into each request (`requesterName`, `claimedByName`, `reviewedByName`) so the feed doesn't need to read `users` for every card.

### Indexes

`firestore.indexes.json` has no composite indexes. The MyShifts query (`requesterUid == uid OR claimedByUid == uid`, ordered by `createdAt`) and the status-filtered queries may need composite indexes once data grows. Firestore shows a link to create the index in the error message if one is missing.

## JSON Schema

Following the 305Soft standard, each collection is defined in JSON Schema (draft 2020-12). Timestamps are written as ISO 8601 date-time strings.

<!-- TODO: confirm this matches the 305Soft JSON schema template from class -->

### `users`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "shiftcover/users",
  "title": "User",
  "type": "object",
  "properties": {
    "uid": { "type": "string" },
    "email": { "type": "string", "format": "email" },
    "displayName": { "type": "string" },
    "photoURL": { "type": "string", "format": "uri" },
    "companyID": { "type": "string" },
    "role": { "type": "string", "default": "employee" },
    "jobRole": { "type": "string", "enum": ["Server", "Bartender", "Host", "Cook", "Manager"] },
    "profileComplete": { "type": "boolean", "default": false },
    "created_time": { "type": "string", "format": "date-time" },
    "phone_number": { "type": "string" },
    "workplaceConnection": { "type": "string" }
  },
  "required": ["uid", "email", "role", "profileComplete", "created_time"],
  "additionalProperties": false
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
    "requesterUid": { "type": "string" },
    "requesterName": { "type": "string", "minLength": 1 },
    "jobRole": { "type": "string" },
    "startAt": { "type": "string", "format": "date-time" },
    "endAt": { "type": "string", "format": "date-time" },
    "note": { "type": "string", "maxLength": 1000 },
    "status": { "type": "string", "enum": ["open", "pending_approval", "approved", "rejected"] },
    "createdAt": { "type": "string", "format": "date-time" },
    "claimedByUid": { "type": "string" },
    "claimedByName": { "type": "string" },
    "claimedAt": { "type": "string", "format": "date-time" },
    "reviewedByUid": { "type": "string" },
    "reviewedByName": { "type": "string" },
    "reviewedAt": { "type": "string", "format": "date-time" }
  },
  "required": ["requesterUid", "requesterName", "jobRole", "startAt", "endAt", "status", "createdAt"],
  "additionalProperties": false
}
```
