# C. UX Flow

## Purpose

This page shows how users move through ShiftCover, from creating an account to getting a shift covered. The main path, the **Golden Path** (US4), is: post a shift, a coworker claims it, a manager approves it.

## Wireframes

Upload each screen image to the wiki (see the note at the bottom), then replace the file names below.

| Screen | Wireframe |
|---|---|
| Login | ![Login](images/wireframe-login.png) |
| Signup | ![Signup](images/wireframe-signup.png) |
| ProfileSetup | ![Profile Setup](images/wireframe-profile-setup.png) |
| HomePage | ![Home](images/wireframe-home.png) |
| MyShifts | ![My Shifts](images/wireframe-my-shifts.png) |
| OpenShifts | ![Open Shifts](images/wireframe-open-shifts.png) |
| RequestCoverage | ![Request Coverage](images/wireframe-request-coverage.png) |
| RequestStatus | ![Request Tracker](images/wireframe-request-status.png) |
| ManagerApprovals | ![Approvals](images/wireframe-manager-approvals.png) |
| Profile | ![Profile](images/wireframe-profile.png) |

### Screen Descriptions

| Screen | Route | Login required | What the user sees and does |
|---|---|---|---|
| **Login** | `/login` | No | "ShiftCover" title and tagline. Email and password (show/hide), **Log In**, **Forgot password?**, and **Sign Up** |
| **Signup** | `/signup` | No | "Create Account" with email, password, and confirm password. Hint: "Password must include a number." The main button label comes from Remote Config `cta_text` |
| **ProfileSetup** | `/profileSetup` | Yes | First-time setup: optional photo, display name, and job role dropdown (Server, Bartender, Host, Cook, Manager). **Complete Setup** |
| **HomePage** | `/homePage` | Yes | Buttons for **Log Out**, **Profile**, **Request coverage**, and **Open shifts** |
| **MyShifts** | `/myShifts` | Yes | "My Shifts": requests the user posted or claimed. Opening page for signed-in users |
| **OpenShifts** | `/openShifts` | Yes | "Open Shifts": coworkers' open requests, each with **Claim Shift** |
| **RequestCoverage** | `/requestCoverage` | Yes | "New Shift Request" form: date, start time, end time, job role, note. **Post Shift Request** |
| **RequestStatus** | `/requestStatus?requestId=` | Yes | "Request Tracker": status and details of one request |
| **ManagerApprovals** | `/managerApprovals` | Yes | "Approvals": requests waiting for approval, with **Approve** and **Reject**. Managers only |
| **Profile** | `/profile` | Yes | Photo, display name, job role, workplace code, app version. **Save Changes** and **Log Out** |

### Bottom Navigation

The bottom tab bar (`CoverageNavigation`, inside `EmployeeBottomNav` and `ManagerBottomNav`) links to My Shifts, Open Shifts, Request Coverage, and Profile. The **Approvals** tab appears only for users whose Firebase ID token has the `manager` custom claim.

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
    Complete -- Yes --> Home[Home Page]
    Setup -- Complete Setup --> Home

    Home -- Request coverage --> Request[Request Coverage]
    Home -- Open shifts --> Open[Open Shifts]
    Home -- Profile --> Profile[Profile]
    Home -- Log Out --> Login

    Request -- Post Shift Request --> Status[Request Status]
    Request -- Close --> Back([Previous page])
    Open -- Claim Shift --> Open
    Open -- View Status --> Status
    MyShifts -- View Status --> Status
    MyShifts -- Settings --> Profile
    Status -- Back --> MyShifts

    Approvals[Manager Approvals] -- Approve / Reject --> Approvals
    Approvals -- View Status --> Status
    Approvals -- History --> Profile

    Profile -- Log Out --> Login
```

The bottom tab bar can also move between My Shifts, Open Shifts, Request Coverage, Profile, and (for managers) Manager Approvals from any page that shows it.

### Golden Path Step by Step

1. **Employee A** opens **Request Coverage**, fills in the date, start and end time, job role, and an optional note, and taps **Post Shift Request**.
2. A `coverage_requests` document is created with status `open`, and the app opens **Request Status** for it.
3. **Employee B** opens **Open Shifts** and taps **Claim Shift**. The status changes to `pending_approval`.
4. A **manager** opens **Manager Approvals** and taps **Approve** or **Reject**. The status changes to `approved` or `rejected`.
5. Both employees can follow the result in **My Shifts** and **Request Status**, which update in real time.

### Rules Built Into the Flow

- An employee can't claim their own request.
- Only `open` requests can be claimed, and not after the shift has started.
- Only `pending_approval` requests can be approved or rejected.
- A new request's start time must be in the future. If the end time is earlier than the start, it's treated as the next day (overnight shift).

<!-- To add images: on any wiki page, click Edit, drag the image into the editor (GitHub uploads it and inserts a Markdown link), then paste that link into the table above. Or clone https://github.com/dcdjr/ShiftCover.wiki.git, add files to an images/ folder, and push. -->
