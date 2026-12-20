## Purpose

Shared Space uses the HEART framework to evaluate user experience, engagement, and application effectiveness.

Firebase Analytics and Cloud Firestore provide information that helps developers understand how users interact with the application, measure the success of application features, and identify areas for improvement.

## HEART Framework

The HEART framework consists of five categories used to evaluate the user experience of an application. Each category identifies goals, signals, and metrics that help measure the application's effectiveness.

### Happiness

Measures how satisfied users are with Shared Space.

**Goal**

Provide users with a positive experience when managing household responsibilities and communicating with roommates.

**Signals**

- Users provide positive feedback.
- Users give high satisfaction ratings.
- Users are willing to recommend the application to others.

**Metrics**

- Net Promoter Score (NPS)
- Average satisfaction rating
- Percentage of positive feedback

### Engagement

Measures how frequently users interact with the application and its features.

**Goal**

Encourage users to actively participate in managing their household and communicating with roommates.

**Signals**

- Users communicate through the household group chat.
- Users interact with roommate profiles.
- Users access household tasks.
- Users navigate between application features.

**Metrics**

- Group chat participation rate
- Screen views
- User engagement events
- Navigation interactions

### Adoption

Measures whether users begin using the application and its features.

**Goal**

Encourage new users to create an account, complete their profile, and join a household.

**Signals**

- Users successfully create accounts.
- Users complete their profiles.
- Users create or join household rooms.
- Users begin interacting with household features.

**Metrics**

- Account creation completion rate
- Profile adoption rate
- Household membership rate

### Retention

Measures whether users continue using Shared Space over time.

**Goal**

Encourage users to regularly return to the application to manage household responsibilities.

**Signals**

- Users return to the application.
- Users continue participating in household communication.
- Users repeatedly access household features.

**Metrics**

- Returning users
- Repeat application sessions
- Weekly user retention rate

### Task Success

Measures whether users successfully complete intended actions within the application.

**Goal**

Allow users to complete important application processes with minimal difficulty.

**Signals**

- Users successfully log in.
- Users successfully complete profile creation.
- Users complete assigned household responsibilities.
- Users successfully complete household-related actions.

**Metrics**

- Login success rate
- Profile completion rate
- Household task completion rate
- Household agreement acceptance rate (planned)

## Metric Collection

The following metrics were identified in the project's METRICS.md documentation.

### Login Button CTR

**Related User Story:** US1 – Account Creation and Login

**HEART Categories:** Adoption and Task Success

Login interactions are tracked using Firebase Analytics.

The following custom events are identified for this metric:

| Event | Description |
|---|---|
| `login_button_tapped` | Records when a user selects the login button. |
| `login_success` | Records when a user successfully signs into their account. |

**Calculation**

Login Success Rate = (Successful Logins / Login Button Taps) × 100

**Purpose**

This metric helps developers determine how often users successfully complete the login process after selecting the login button. It can also help identify potential issues with the authentication process.

### Profile Completion Rate

**Related User Story:** US3 – Create Profile

**HEART Categories:** Adoption and Task Success

Firebase Analytics is used to measure how many users complete profile creation after opening the profile creation page.

The following events are identified for this metric:

| Event | Description |
|---|---|
| `screen_view` | Records when a user accesses the profile creation page. |
| `profile_completed` | Records when a user successfully creates their profile. |

The screen_view event is filtered to the CreateProfilePage to identify users who begin profile creation.

The profile_completed Boolean field in the users collection also identifies whether a user has completed their profile.

**Calculation**

Profile Completion Rate = (Users Who Complete Their Profile / Users Who Start Profile Creation) × 100

Each user is counted once within the same measurement period.

**Purpose**

This metric helps determine whether the profile creation process is easy for users to complete. It can also help identify whether users are leaving the page or skipping profile creation.

### Household Agreement Acceptance Rate

**Related User Story:** US4 – Establish Household Agreements

**HEART Category:** Task Success

The planned household agreement metric measures how many household members accept the latest version of an agreement.

The proposed information collected includes:

- Agreement ID
- Agreement version
- User identification
- Acceptance timestamp

When a user selects Agree, their acknowledgment and timestamp would be stored in Firestore.

**Calculation**

Agreement Acceptance Rate = (Members Who Accepted / Total Current Household Members) × 100

**Purpose**

This metric would help identify household agreements that are still awaiting responses and determine whether household members are successfully completing the agreement process.

### User Group Chat

**HEART Category:** Engagement

The group chat metric measures how many household members participate in household communication.

A user is considered an active participant when they contribute at least one message to the household group chat.

The measurement plan uses Firebase Analytics to identify individual users who contribute to household communication.

**Calculation**

Group Chat Participation Rate = (Unique Participating Members / Total Household Members) × 100

**Purpose**

This metric helps determine whether roommates are actively using the application's communication features.

## User Satisfaction and Feedback

### Net Promoter Score (NPS)

**HEART Category:** Happiness

Shared Space collects recommendation scores through the Review page.

Users are asked how likely they are to recommend Shared Space to someone else using a scale from 0 to 10.

Users are categorized into three groups:

| Category | Score | Description |
|---|---|---|
| Promoters | 9–10 | Users who are highly likely to recommend the application. |
| Passives | 7–8 | Users who are generally satisfied but less likely to actively recommend the application. |
| Detractors | 0–6 | Users who are less likely to recommend the application. |

**Calculation**

NPS = Percentage of Promoters - Percentage of Detractors

The resulting score can range from -100 to 100.

### User Satisfaction Rating

Users can provide a satisfaction rating using a five-star rating system.

**Calculation**

Average Satisfaction Rating = Total Satisfaction Ratings / Number of Submitted Ratings

### Feedback Sentiment

Users can select one of three options to describe their experience with Shared Space:

- Positive
- Neutral
- Negative

**Calculation**

Positive Feedback Rate = (Positive Responses / Total Feedback Responses) × 100

### Feedback Storage

User feedback is stored in the app_reviews collection in Cloud Firestore.

| Field | Purpose |
|---|---|
| `user_ref` | Identifies the user submitting the review. |
| `satisfaction_rating` | Stores the user's satisfaction rating. |
| `feedback_sentiment` | Stores the user's selected feedback sentiment. |
| `created_at` | Records when the review was submitted. |
| `nps_score` | Stores the user's recommendation score. |

The review_completed field in the users collection helps the application determine whether a user has already completed a review.

Skipped reviews are excluded from satisfaction and recommendation calculations.

## Firebase Analytics

Firebase Analytics collects information about application usage and user interactions.

The development team can use this information to evaluate user behavior, identify frequently accessed features, and support A/B testing.

### Recorded Events

Examples of recorded Firebase Analytics events include:

| Event Name | Purpose |
|---|---|
| `screen_view` | Tracks application screen views. |
| `session_start` | Tracks application sessions. |
| `user_engagement` | Tracks user engagement. |
| `NAVIGATION_BAR_RoommateButton_ON_TAP` | Tracks roommate navigation button interactions. |
| `RoommateButton_navigate_to` | Tracks navigation to roommate information. |
| `HomeButton_navigate_to` | Tracks navigation to the home page. |
| `Button_backend_call` | Tracks backend button actions. |
| `Login_Button_google_analytics_event` | Tracks a login-related Analytics event. |
| `page_view` | Tracks web page views. |

## Firebase Analytics Results

The following information was collected between November 21, 2026, and December 18, 2026, over a 28-day reporting period.

### General Application Statistics

| Metric | Result |
|---|---:|
| Total Events | 4,490 |
| Total Users | 73 |
| Event Count per Active User | 61.51 |
| Recorded Event Types | 118 |

### User Interaction Statistics

| Event | Event Count | Total Users |
|---|---:|---:|
| Screen Views | 769 | 72 |
| Roommate Button Interactions | 312 | 44 |
| Roommate Navigation | 312 | 44 |
| Backend Button Calls | 185 | 29 |
| Home Navigation | 129 | 15 |
| Login-Related Events | 128 | 46 |
| User Engagement | 96 | 44 |
| Session Starts | 90 | 73 |
| Page Views | 88 | 50 |

### Firebase Analytics Dashboard

<p align="center">
  <img width="900" alt="Shared Space Firebase Analytics Dashboard" src="https://github.com/user-attachments/assets/1ac545af-c60a-47c5-8dd8-2112c77aef08" />
</p>

### Results Analysis

The collected data shows that Shared Space recorded 4,490 events across 73 users during the reporting period.

Screen views were the most frequently recorded event, followed by interactions involving the roommate navigation button. These results show that users interacted with multiple areas of the application, including authentication, navigation, and household features.

The collected information can help the development team identify frequently accessed features and determine which areas of the application may need improvement.

Additional event data is needed to calculate individual login success rates, profile completion rates, and other conversion metrics.

## A/B Testing and Metrics

The development team uses A/B testing plans to evaluate how changes to application features may affect user behavior.

| A/B Test | Metrics Used |
|---|---|
| One-Screen vs Two-Screen Login and Sign Up | Adoption, Login Button CTR, Retention |
| Roommate Profile Background Colors | Happiness, Engagement, Adoption, Retention, Task Success |
| Full Profile Form vs Simplified Profile Form | Adoption, Engagement, Task Success |
| Household Agreement Button Wording | Task Success, Agreement Acceptance Completion Rate |

Additional information about Firebase A/B Testing, Remote Config, and the individual experiments is documented in the Backend Services section.

---

[Back to Home](Home)