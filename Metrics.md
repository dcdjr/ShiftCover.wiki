# E. Metrics

## Metrics Description: HEART Framework

ShiftCover measures success with Google's **HEART** framework: Happiness, Engagement, Adoption, Retention, and Task success. Each category has a goal, a signal we can observe, and a metric we can calculate.

Full framework: [ShiftCover HEART Framework (slides)](https://docs.google.com/presentation/d/14IjMt2WgoP-ft09WT0uNze7tItp1O0Umyrae79a5vgI/edit?slide=id.gc8216bd24_20_0#slide=id.gc8216bd24_20_0)

| Category | Goal | Signal | Metric | Status |
|---|---|---|---|---|
| **Happiness** | Users are satisfied enough to recommend ShiftCover | NPS survey answers after the Golden Path | **Net Promoter Score (NPS)** | Planned |
| **Engagement** | Users open the app regularly to manage shifts | Sessions and engagement events | **Daily Active Users (DAU)** | Collecting |
| **Adoption** | New employees and managers join ShiftCover | New Firebase Auth accounts | **New User Signups per Week** | Collecting |
| **Retention** | Users come back after their first visit | Return visits after `first_open` | **7-Day Retention Rate** | Collecting |
| **Task success** | Employees can easily request and get coverage | Request Coverage page views and posted requests | **Request Coverage CTR** and **Coverage Requests Created per Week** | Partly collecting |

<!-- TODO: confirm goals and signals match the HEART slides -->

## Metrics Collection

*(Formerly [METRICS.md](https://github.com/dcdjr/ShiftCover/blob/main/docs/METRICS.md))*

### Adoption: New User Signups per Week

- **Source:** Firebase Authentication (Console > Authentication > Users)
- **How:** Firebase records the creation date of every account, so we count new accounts per week. `users.created_time` in Firestore gives the same count.
- **Note:** FlutterFlow's built-in `sign_up` analytics event is **not** logged, because sign up runs through the `shiftCoverAuthFlow` custom action instead of FlutterFlow's auth action. To track it in Analytics, add a **Log Firebase Event** (`sign_up`) after a successful sign up.

### Engagement: Daily Active Users (DAU)

- **Source:** Firebase Analytics dashboard
- **How:** Firebase automatically collects `session_start` and `user_engagement`, so the dashboard reports unique active users per day without extra code.

### Retention: 7-Day Retention

- **Source:** Firebase Analytics retention report
- **How:** Uses the automatically collected `first_open` and engagement events to measure how many users return within seven days of first opening ShiftCover.

### Task Success: Request Coverage CTR

- **Source:** Firebase Analytics
- **Available now:** `screen_view` events for each page (including `RequestCoverage` and `OpenShifts`) and FlutterFlow's automatic `<PAGE>_<widget>_ON_TAP` events.
- **Planned:** a custom `request_coverage_clicked` event on the HomePage **Request coverage** button and the bottom nav tab.
- **Formula:** CTR = (Request Coverage taps ÷ qualifying page views) × 100

### Task Success: Coverage Requests Created per Week

- **Source:** Cloud Firestore `coverage_requests` collection
- **How:** Count documents per week by their `createdAt` server timestamp. Claimed and approved counts come from `claimedAt` and `reviewedAt`.

### Happiness: Net Promoter Score (NPS)

- **Status:** Planned. Not built in the app yet.
- **Plan:** After the Golden Path (a request is approved, or a user picks up a shift), show a bottom sheet: "How likely are you to recommend ShiftCover to a coworker? (0-10)." Save the answer to an `nps_responses` collection (`user_id`, `score`, `role`, `timestamp`) and log a custom `nps_submitted` event. Ask each user at most once every 30 days.
- **Formula:** NPS = % promoters (9-10) minus % detractors (0-6)

## Event Summary

| Event | Type | Logged when | Used for | Status |
|---|---|---|---|---|
| `session_start` | Automatic | App session begins | DAU | Logged |
| `user_engagement` | Automatic | App is in the foreground | DAU | Logged |
| `first_open` | Automatic | First launch after install | Retention | Logged |
| `screen_view` | Automatic (with `screen_name`) | Any page is shown | CTR denominator, A/B tests | Logged |
| `<PAGE>_<widget>_ON_TAP` | FlutterFlow automatic | A button with an action is tapped (for example `LOGIN_PAGE_confirmLoginEmail_ON_TAP`) | Interaction counts | Logged |
| `sign_up` | Recommended | Account is created | Adoption, A/B Tests 2 and 3 | Not logged |
| `request_coverage_clicked` | Custom | Request coverage tapped | CTR, A/B Tests 1 and 4 | Planned |
| `nps_submitted` | Custom | NPS survey submitted | Happiness | Planned |
