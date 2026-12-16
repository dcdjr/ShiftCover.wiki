# E. Metrics

## Metrics Description: HEART Framework

ShiftCover measures success with Google's **HEART** framework: Happiness, Engagement, Adoption, Retention, and Task success. Each category has a goal, a signal we can observe, and a metric we can calculate. All six metrics are collected in the final version of the app.

Full framework: [ShiftCover HEART Framework (slides)](https://docs.google.com/presentation/d/14IjMt2WgoP-ft09WT0uNze7tItp1O0Umyrae79a5vgI/edit?slide=id.gc8216bd24_20_0#slide=id.gc8216bd24_20_0)

| Category | Goal | Signal | Metric | Status |
|---|---|---|---|---|
| **Happiness** | Users are satisfied enough to recommend ShiftCover | Answers to the in-app NPS survey | **Net Promoter Score (NPS)** | Collecting |
| **Engagement** | Users open the app regularly to manage shifts | Sessions and engagement events | **Daily Active Users (DAU)** | Collecting |
| **Adoption** | New employees and managers join ShiftCover | New accounts and `sign_up` events | **New User Signups per Week** | Collecting |
| **Retention** | Users come back after their first visit | Return visits after `first_open` | **7-Day Retention Rate** | Collecting |
| **Task success** | Employees can easily request and get coverage | Request Coverage page views, button taps, and created requests | **Request Coverage CTR** and **Coverage Requests Created per Week** | Collecting |

## Metrics Collection

*(Also documented in [METRICS.md](https://github.com/dcdjr/ShiftCover/blob/main/docs/METRICS.md))*

### Happiness: Net Promoter Score (NPS)

- **Source:** Cloud Firestore `nps_responses` and the `nps_submitted` Analytics event
- **How:** Signed-in users tap **Rate ShiftCover** on the Profile page and answer "How likely are you to recommend ShiftCover?" (0-10). Each answer is saved to `nps_responses/{uid}` with `user_id`, `score`, `role`, and `timestamp`, so only a user's latest answer counts. After saving, the app logs `nps_submitted` with the score.
- **Formula:** NPS = % promoters (9-10) minus % detractors (0-6)

### Engagement: Daily Active Users (DAU)

- **Source:** Firebase Analytics dashboard
- **How:** Firebase automatically collects `session_start` and `user_engagement`, so the dashboard reports unique active users per day without extra code.

### Adoption: New User Signups per Week

- **Source:** Firebase Authentication (Console > Authentication > Users) and the `sign_up` Analytics event
- **How:** Firebase records the creation date of every account, so we count new accounts per week. `shiftCoverAuthFlow` also logs `sign_up` (method `email`) right after an account is created.

### Retention: 7-Day Retention

- **Source:** Firebase Analytics retention report
- **How:** Uses the automatically collected `first_open` and engagement events to measure how many users return within seven days of first opening ShiftCover.

### Task Success: Request Coverage CTR

- **Source:** Firebase Analytics
- **How:** Opening the Request Coverage page logs `screen_view` with `screen_name = RequestCoverage`. Tapping a request button logs `request_coverage_clicked` with `button_name = post_shift_request`.
- **Formula:** CTR = (`request_coverage_clicked` count ÷ RequestCoverage `screen_view` count) × 100, for the same dates and platform
- **Note:** Clicks include attempts that fail validation, so CTR measures button engagement. Requests that are actually created are counted separately below.

### Task Success: Coverage Requests Created per Week

- **Source:** Cloud Firestore `coverage_requests` and the `coverage_requested` Analytics event
- **How:** Count documents per week by their `createdAt` server timestamp. The app also logs `coverage_requested` with the new `request_id` once a request is created. Claimed and approved counts come from `claimedAt` and `reviewedAt`.

## Event Summary

| Event | Type | Logged when | Used for |
|---|---|---|---|
| `session_start` | Automatic | App session begins | DAU |
| `user_engagement` | Automatic | App is in the foreground | DAU |
| `first_open` | Automatic | First launch after install | Retention |
| `screen_view` | FlutterFlow (with `screen_name`) | Any page is shown | CTR denominator, A/B tests |
| `<PAGE>_<widget>_ON_TAP` | FlutterFlow automatic | A button with an action is tapped | Interaction counts |
| `sign_up` | Recommended | Account is created | Adoption, sign up A/B test |
| `request_coverage_clicked` | Custom | A Request Coverage post button is tapped | CTR |
| `coverage_requested` | Custom | A coverage request is created | Coverage requests per week |
| `nps_submitted` | Custom | NPS answer is saved | Happiness |

## A/B Test

| Test | Parameter | Control (A) | Variant (B) | Goal metric | Status |
|---|---|---|---|---|---|
| Sign up button wording (US1) | Remote Config `cta_text` | "Create Account" | "Sign Up" | `sign_up` (New User Signups) | Running since Nov 4, 2026 as two experiments: Web (23 users) and Android (11 users). Not statistically significant yet |

Full hypotheses: [ABTEST.md](https://github.com/dcdjr/ShiftCover/blob/main/docs/ABTEST.md)

## Final Results

<!-- PLACEHOLDER: add the final metric screenshots and values -->

| Metric | Value to date | Screenshot |
|---|---|---|
| NPS | [VALUE] | ![NPS](images/metric-nps.png) |
| Daily Active Users | [VALUE] | ![DAU](images/metric-dau.png) |
| New User Signups | [VALUE] | ![Signups](images/metric-signups.png) |
| 7-Day Retention | [VALUE] | ![Retention](images/metric-retention.png) |
| Request Coverage CTR | [VALUE] | ![CTR](images/metric-ctr.png) |
| Coverage Requests Created | [VALUE] | ![Requests](images/metric-requests.png) |
