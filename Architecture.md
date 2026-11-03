# B. Architecture

## Purpose

This page describes how ShiftCover is built: a Flutter app made in FlutterFlow on the frontend, and Firebase services as the backend. Most of the app's logic lives in custom code inside the FlutterFlow project.

## Architecture Diagram

ShiftCover is serverless. The app talks directly to Firebase through the Firebase SDKs. There is no custom web server or REST API.

```mermaid
flowchart LR
    subgraph App["Flutter App (FlutterFlow)"]
        Pages[10 Pages]
        Comp[Components<br/>Button, TopBar, SectionHeader,<br/>EmployeeBottomNav, ManagerBottomNav]
        AuthFlow[Custom Action<br/>shiftCoverAuthFlow]
        Widgets[Custom Widgets<br/>CoverageRequestForm<br/>CoverageRequestFeed<br/>CoverageNavigation]
    end

    subgraph Firebase["Firebase Backend"]
        Auth[Firebase Authentication]
        Users[(Firestore: users)]
        Reqs[(Firestore: coverage_requests)]
        Storage[(Firebase Storage)]
        RC[Remote Config]
        GA[Analytics]
        CF[Cloud Function<br/>onUserDeleted]
    end

    Pages --> Comp
    Pages --> AuthFlow
    Pages --> Widgets
    AuthFlow -- sign up / log in / reset / log out --> Auth
    AuthFlow -- create & update profile --> Users
    AuthFlow -- upload photo --> Storage
    Widgets -- post, claim, approve, real-time streams --> Reqs
    Widgets -- read profile --> Users
    Widgets -- manager claim on ID token --> Auth
    Pages -- cta_text --> RC
    Pages -- automatic events --> GA
    Auth -- account deleted --> CF
    CF -- delete users/uid --> Users
```

<!-- Optional: export this diagram as an image and embed it:
![ShiftCover Architecture](images/architecture.png) -->

## Frontend Architecture

The frontend is a Flutter app generated and edited in **FlutterFlow**. FlutterFlow handles pages, layout, and routing. The coverage features and all auth logic are written as custom Dart code inside the project.

### Structure

| Part | What it contains |
|---|---|
| **Pages (10)** | Login, Signup, ProfileSetup, HomePage, MyShifts, OpenShifts, RequestCoverage, RequestStatus, ManagerApprovals, Profile (see [UX Flow](UX-Flow)) |
| **Routing** | `/` opens MyShifts if signed in, otherwise Login. Pages that require login send signed-out users to Login |
| **Custom action** | `shiftCoverAuthFlow` handles every auth and profile operation |
| **Custom widgets** | `CoverageRequestForm`, `CoverageRequestFeed`, `CoverageNavigation` handle the coverage features |
| **Components** | Reusable UI pieces (see below) |
| **State** | No App State. `profileRefresh` (Boolean) Page State on Profile and ProfileSetup, used to refresh the avatar after a photo upload |

### Custom Code

| Name | Type | Responsibility |
|---|---|---|
| `shiftCoverAuthFlow` | Custom action | Sign up, log in, password reset, log out, profile setup and edits, photo upload, and routing to HomePage, ProfileSetup, or Login |
| `CoverageRequestForm` | Custom widget | Form for date, start time, end time, job role, and note. Creates a `coverage_requests` document |
| `CoverageRequestFeed` | Custom widget | Real-time list or detail of coverage requests with Claim, Approve, Reject, and View Status. Modes: `open`, `mine`, `manager`, `status` |
| `CoverageNavigation` | Custom widget | Bottom tab bar. Adds the Approvals tab when the user has the `manager` custom claim |
| `signupError` | Custom function | Returns a validation message for sign up fields. Not currently called |

### Components in Use

| Component | Used on |
|---|---|
| `Button` | Login, Signup, ProfileSetup, Profile |
| `TopBar` | ProfileSetup |
| `SectionHeader` | Profile |
| `EmployeeBottomNav` | MyShifts, OpenShifts, RequestCoverage, RequestStatus, Profile |
| `ManagerBottomNav` | ManagerApprovals |
| `NavItem`, `TabItem` | Only inside other components |

Fourteen other components (for example `ApprovalCard`, `ShiftCard`, `RequestTracker`, `StepIndicator`) exist in the project but are not placed on any page. They are left over from UI design work and can be removed or wired in later.

### Libraries Used

| Package | Purpose |
|---|---|
| `firebase_core`, `firebase_auth` | Firebase setup and authentication |
| `cloud_firestore` | Reading and writing `users` and `coverage_requests` |
| `firebase_storage` | Uploading profile photos (added as a custom dependency) |
| `image_picker` | Picking a profile photo from the gallery (added as a custom dependency) |
| `firebase_analytics` | Automatic analytics events |
| `firebase_remote_config` | Loading `cta_text` for the Signup button |
| `go_router` | Page routing |
| `cached_network_image` | Displaying profile photos |
| `google_fonts` | Typography |

## Backend Architecture

ShiftCover uses Firebase as a Backend-as-a-Service. Each service is described on the [Backend Services](Backend-Services) page.

| Component | Role in ShiftCover |
|---|---|
| **Server** | None. Logic runs in the app's custom code and in one Cloud Function |
| **Database** | Cloud Firestore with two collections, `users` and `coverage_requests` (see [Database Schema](Database-Schema)) |
| **Authentication** | Firebase Authentication with email and password. Manager access uses a `manager` custom claim on the ID token |
| **Storage** | Firebase Storage holds profile photos at `users/{uid}/uploads/` |
| **Cloud Functions** | `onUserDeleted` removes a user's Firestore document when their account is deleted |
| **Third-party services** | Firebase Analytics and Remote Config |
