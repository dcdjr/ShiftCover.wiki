# C. UX Flow

## Purpose

This page shows how users move through ShiftCover, from creating an account to getting a shift covered. The main path, the **Golden Path** (US4), is: an employee requests coverage for an assigned shift, a coworker claims it, and a manager approves it.

## Screenshots

<!-- PLACEHOLDER: replace each image with a screenshot of the final app (see the note at the bottom of this page) -->

| Screen | Screenshot |
|---|---|
| Login | ![Login](images/screen-login.png) |
| Signup | ![Signup](images/screen-signup.png) |
| ProfileSetup | ![Profile Setup](images/screen-profile-setup.png) |
| MyShifts (no workplace yet) | ![My Shifts setup](images/screen-my-shifts-setup.png) |
| MyShifts (manager) | ![My Shifts manager](images/screen-my-shifts-manager.png) |
| MyShifts (employee) | ![My Shifts employee](images/screen-my-shifts-employee.png) |
| RequestCoverage | ![Request Coverage](images/screen-request-coverage.png) |
| OpenShifts | ![Open Shifts](images/screen-open-shifts.png) |
| RequestStatus | ![Request Status](images/screen-request-status.png) |
| ManagerApprovals | ![Approvals](images/screen-manager-approvals.png) |
| Notifications | ![Notifications](images/screen-notifications.png) |
| Profile | ![Profile](images/screen-profile.png) |

### Screen Descriptions

| Screen | Route | Login required | What the user sees and does |
|---|---|---|---|
| **Login** | `/login` | No | "ShiftCover" title and tagline. Email and password (show/hide), **Log In**, **Forgot password?**, and **Sign Up** |
| **Signup** | `/signup` | No | "Create Account" with email, password, and confirm password. Hint: "Password must include a number." The main button label comes from Remote Config `cta_text` |
| **ProfileSetup** | `/profileSetup` | Yes | First-time setup: optional photo, display name, and job role. **Complete Setup** |
| **HomePage** | `/homePage` | Yes | Redirects straight to MyShifts on load |
| **MyShifts** | `/myShifts` | Yes | Opening page for signed-in users. Without a workplace: **Create workplace as manager** or enter an **Invite code** and **Join workplace**. With a workplace: Upcoming and History tabs for the user's shifts, **Find available shifts**, and **My coverage requests**. Managers also get **Assign shift**, **Invite coworker**, **Approvals**, and a **View team schedule** toggle. AdMob banner above the bottom navigation |
| **RequestCoverage** | `/requestCoverage` | Yes | Pick one of your upcoming assigned shifts and add a note. **Recommend coworkers** will rank eligible coworkers (US5). Until that function is deployed, it shows "Recommendations are not configured yet." Post the request to the whole workplace or to one coworker |
| **OpenShifts** | `/openShifts` | Yes | "Open Shifts": open requests from coworkers in the same workplace, each with **Claim shift** |
| **RequestStatus** | `/requestStatus?requestId=` | Yes | "Request status": details and status of one request. The requester can **Withdraw request** while it is open |
| **ManagerApprovals** | `/managerApprovals` | Yes | "Approvals": claimed requests waiting for review, with **Approve** and **Reject**. Managers only |
| **Notifications** | `/notifications` | Yes | List of the user's notifications, newest first. Tapping one opens its request. **Mark all as read** |
| **Profile** | `/profile` | Yes | Photo, display name, job title, workplace summary, push notifications switch, NPS survey, **Save changes**, and **Log out** |

### Bottom Navigation

The bottom tab bar (`CoverageNavigation`) links to My Shifts, Open Shifts, Request, and Profile. The **Approvals** tab appears only for users whose `workplace_members` role is `manager`. The bell icon on MyShifts opens Notifications and shows the unread count.

## App Screen Flow

```mermaid
flowchart TD
    Start([Open App]) --> Signed{Signed in?}
    Signed -- No --> Login[Login]
    Signed -- Yes --> MyShifts[My Shifts]

    Login -- Sign Up --> Signup[Signup]
    Signup -- Login --> Login
    Login -- Forgot password? --> Reset[/Reset email sent/]
    Reset --> Login

    Login -- Log In --> Complete{Profile complete?}
    Signup -- Create Account --> Complete
    Complete -- No --> Setup[Profile Setup]
    Complete -- Yes --> MyShifts
    Setup -- Complete Setup --> MyShifts

    MyShifts --> HasWp{In a workplace?}
    HasWp -- No --> Join[Create workplace or join with invite code]
    Join --> MyShifts
    HasWp -- Yes --> Schedule[Upcoming and History shifts]

    Schedule -- Request coverage --> Request[Request Coverage]
    Schedule -- Find available shifts --> Open[Open Shifts]
    Schedule -- Bell --> Notif[Notifications]
    Schedule -- Approvals, managers --> Approvals[Manager Approvals]
    Schedule -- Settings --> Profile[Profile]

    Request -- Post request --> Status[Request Status]
    Open -- Claim shift --> Status
    Approvals -- Approve / Reject --> Approvals
    Approvals -- Review details --> Status
    Notif -- Tap notification --> Status
    Status -- Back --> MyShifts

    Profile -- Log out --> Login
```

The bottom tab bar can also move between My Shifts, Open Shifts, Request, Profile, and (for managers) Approvals from any page that shows it.

### Golden Path Step by Step

1. A **manager** creates a workplace, invites coworkers with invite codes, and assigns shifts with **Assign shift**.
2. **Employee A** opens **Request Coverage**, picks one of their assigned shifts, adds a note, and can tap **Recommend coworkers**. They post the request to the workplace or to one coworker.
3. A `coverage_requests` document is created with status `open`. Coworkers with the same job role and the managers get a notification.
4. **Employee B** opens **Open Shifts** and taps **Claim shift**. The status changes to `pending_approval`, and Employee A and the managers are notified.
5. The **manager** opens **Approvals** and taps **Approve** or **Reject**. On approve, the shift moves to Employee B. On reject, Employee A keeps the shift.
6. Both employees get a notification and can follow the result in **My Shifts**, **Request Status**, and **Notifications**.

### Rules Built Into the Flow

- An employee can only see and claim requests from their own workplace.
- An employee can't claim their own request, and only `open` requests can be claimed before the shift starts.
- Only managers of the workplace can assign shifts, create invites, and approve or reject claims.
- Invite codes can be used once and expire after seven days.
- The requester can withdraw an `open` request. Their shift assignment doesn't change.
- If a request is still unclaimed 24 hours and 2 hours before the shift, the requester and managers get a warning.

<!-- To add images: on any wiki page, click Edit, drag the image into the editor (GitHub uploads it and inserts a Markdown link), then paste that link into the table above in place of the placeholder path. -->
