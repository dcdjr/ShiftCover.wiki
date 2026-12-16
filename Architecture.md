# B. Architecture

## Purpose

This page describes how ShiftCover is built: a Flutter app made in FlutterFlow on the frontend, and Firebase services as the backend. Pages and layout come from FlutterFlow. The coverage, workplace, and notification logic lives in custom code and Cloud Functions.

## Architecture Diagram

ShiftCover is serverless. The app talks to Firebase through the Firebase SDKs and calls Cloud Functions for any action that changes workplace data. There is no custom web server or REST API.

```mermaid
flowchart LR
    subgraph App["Flutter App (FlutterFlow)"]
        Pages[11 Pages]
        Comp[Components<br/>Button, TopBar, SectionHeader,<br/>EmployeeBottomNav, ManagerBottomNav]
        Actions[Custom Actions<br/>shiftCoverAuthFlow<br/>markAllNotificationsRead<br/>closeCoveragePage]
        Widgets[Custom Widgets<br/>WorkplaceHub, CoverageRequestForm,<br/>CoverageRequestFeed, CoverageNavigation,<br/>WorkplaceSummary, PushNotificationsSwitch,<br/>NpsSurveyButton]
        Ad[AdMob Banner]
    end

    subgraph Firebase["Firebase Backend"]
        Auth[Firebase Authentication]
        DB[(Cloud Firestore<br/>users, workplaces,<br/>workplace_members, shifts,<br/>coverage_requests, notifications,<br/>nps_responses)]
        Storage[(Firebase Storage)]
        Callable[Callable Functions<br/>shiftCoverWorkplace<br/>shiftCoverRecommendations (planned)]
        Triggers[Triggered Functions<br/>onCoverageRequestWrite<br/>coverageTimeChecks every 15 min<br/>onUserDeleted]
        FCM[Cloud Messaging]
        RC[Remote Config + A/B Testing]
        GA[Analytics]
    end

    AdMob[Google AdMob]

    Pages --> Comp
    Pages --> Actions
    Pages --> Widgets
    Pages --> Ad
    Actions -- sign up / log in / reset / log out --> Auth
    Actions -- profile, mark notifications read --> DB
    Actions -- upload photo --> Storage
    Widgets -- real-time reads --> DB
    Widgets -- create/join workplace, invite,<br/>assign, request, claim, approve --> Callable
    Widgets -- recommend coworkers --> Callable
    Callable -- validated writes --> DB
    DB -- coverage request changes --> Triggers
    Triggers -- notifications + push --> DB
    Triggers --> FCM
    Pages -- cta_text --> RC
    Pages -- events --> GA
    Ad --> AdMob
```

## Frontend Architecture

The frontend is a Flutter app generated and edited in **FlutterFlow**. FlutterFlow handles pages, layout, routing, and push notification setup. The workplace and coverage features are custom Dart widgets that call Cloud Functions.

### Environments

The FlutterFlow project has two Dev Environments, **Development** and **Production**. The `debugMode` environment value is `true` in Development and `false` in Production. Releases are built from Production.

### Structure

| Part | What it contains |
|---|---|
| **Pages (11)** | Login, Signup, ProfileSetup, HomePage, MyShifts, OpenShifts, RequestCoverage, RequestStatus, ManagerApprovals, Notifications, Profile (see [UX Flow](UX-Flow)) |
| **Routing** | `/` opens MyShifts if signed in, otherwise Login. HomePage redirects to MyShifts on load. Pages that require login send signed-out users to Login |
| **Custom actions** | `shiftCoverAuthFlow`, `markAllNotificationsRead`, `closeCoveragePage` |
| **Custom widgets** | Seven widgets for workplaces, coverage, navigation, notifications, and NPS (below) |
| **Components** | Reusable UI pieces (below) |
| **Push notifications** | FlutterFlow push notifications, with `PushNotificationsHandler` wrapping each page so a tapped push opens RequestStatus |

### Custom Code

| Name | Type | Responsibility |
|---|---|---|
| `shiftCoverAuthFlow` | Custom action | Sign up, log in, password reset, log out, profile setup and edits, photo upload, and routing after login |
| `markAllNotificationsRead` | Custom action | Marks every unread notification for the signed-in user as read, in batches of 400 |
| `closeCoveragePage` | Custom action | Closes the Request Coverage page, or goes to MyShifts if there is no page to go back to |
| `WorkplaceHub` | Custom widget | The main MyShifts content: create or join a workplace, invite coworkers, assign and cancel shifts, Upcoming and History tabs, team schedule toggle |
| `CoverageRequestForm` | Custom widget | Pick one of your assigned shifts, add a note, and post the request to the workplace or one coworker. Its **Recommend coworkers** button calls `shiftCoverRecommendations`, which is not deployed yet (US5) |
| `CoverageRequestFeed` | Custom widget | Real-time list or detail of coverage requests with Claim, Approve, Reject, Withdraw, and View Status. Modes: `open`, `mine`, `manager`, `status` |
| `CoverageNavigation` | Custom widget | Bottom tab bar. Shows the Approvals tab when the user is a manager in `workplace_members` |
| `WorkplaceSummary` | Custom widget | Workplace name and the user's role on the Profile page |
| `PushNotificationsSwitch` | Custom widget | Lets a user turn push notifications on or off (`users.notificationsEnabled`) |
| `NpsSurveyButton` | Custom widget | Net Promoter Score survey (0-10), saved to `nps_responses` |
| `signupError` | Custom function | Returns a validation message for sign up fields. Not currently called |

### Components in Use

| Component | Used on |
|---|---|
| `Button` | Login, Signup, ProfileSetup, Profile |
| `TopBar` | ProfileSetup |
| `SectionHeader` | Profile |
| `EmployeeBottomNav` | MyShifts, OpenShifts, RequestCoverage, RequestStatus, Profile |
| `ManagerBottomNav` | ManagerApprovals |
| `NotificationsEmpty` | Notifications (empty state) |
| `NavItem`, `TabItem` | Only inside other components |

Other components (for example `ApprovalCard`, `ShiftCard`, `RequestTracker`, `StepIndicator`) exist in the project but are not placed on any page. They are left over from UI design work.

### Libraries Used

| Package | Purpose |
|---|---|
| `firebase_core`, `firebase_auth` | Firebase setup and authentication |
| `cloud_firestore` | Real-time reads of workplace, shift, request, and notification data |
| `cloud_functions` | Calling `shiftCoverWorkplace` and `shiftCoverRecommendations` |
| `firebase_messaging` | Push notifications |
| `firebase_storage`, `image_picker` | Picking and uploading profile photos |
| `firebase_analytics` | Automatic and custom analytics events |
| `firebase_remote_config` | Loading `cta_text` for the Signup button |
| `google_mobile_ads` | AdMob banner on MyShifts |
| `go_router` | Page routing |
| `cached_network_image` | Displaying profile photos |
| `google_fonts` | Typography |

## Backend Architecture

ShiftCover uses Firebase as a Backend-as-a-Service. Each service is described on the [Backend Services](Backend-Services) page.

| Component | Role in ShiftCover |
|---|---|
| **Server** | None. Server logic runs in Cloud Functions |
| **Database** | Cloud Firestore with eight collections, including the server-only `workplace_invites` (see [Database Schema](Database-Schema)) |
| **Authentication** | Firebase Authentication with email and password |
| **Access control** | A user's workplace and role (`employee` or `manager`) come from `workplace_members`. Managers can only act on their own workplace |
| **Storage** | Firebase Storage holds profile photos at `users/{uid}/uploads/` |
| **Cloud Functions** | Callable function for workplace actions (the recommendations function is planned for US5); triggers for notifications, unclaimed-shift warnings, and account cleanup |
| **Messaging** | Firebase Cloud Messaging sends push notifications queued in `ff_push_notifications` |
| **Third-party services** | Google AdMob, Firebase Analytics, Remote Config, A/B Testing |

## Screenshots

<!-- PLACEHOLDER: add a screenshot of the FlutterFlow page list or widget tree once the final app pictures are ready -->
![FlutterFlow project structure](images/flutterflow-structure.png)
