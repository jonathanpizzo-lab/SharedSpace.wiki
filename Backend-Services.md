## Purpose

Shared Space uses Firebase to provide backend services for user authentication, database management, file storage, analytics, and A/B testing.

These services allow the application to store information, manage user accounts, control database permissions, and collect data about application usage.

## Authentication

### Firebase Authentication

Shared Space uses Firebase Authentication to manage user accounts and authentication sessions.

### Authentication Methods

The following authentication provider is enabled:

- Email and Password

<p align="center">
  <img width="900" alt="Firebase Authentication Sign-in Methods" src="https://github.com/user-attachments/assets/109d4a6c-c34b-4206-817a-ae6eee8b50fa" />
</p>

### Authentication Process

1. The user creates an account or enters existing login credentials.
2. Firebase Authentication verifies the provided credentials.
3. The application identifies the authenticated user through their unique identification number (UID).
4. The application retrieves the corresponding Firestore user document.
5. The application checks profile completion and room membership.
6. The user is directed to the appropriate application page.

### Profile and Room Verification

The application uses the following Firestore fields to determine the user's application state:

| Field | Purpose |
|---|---|
| `profile_completed` | Determines whether the user has completed profile creation. |
| `profile_setup_seen` | Determines whether the user has previously accessed profile setup. |
| `room_ref` | Identifies the user's current household room. |
| `review_completed` | Determines whether the user has completed an application review. |

The Authenticator_check page helps determine where users should be directed based on their authentication status and account information.

## Cloud Firestore

Cloud Firestore is used to store and manage application information.

### Collections

| Collection | Purpose |
|---|---|
| users | Stores account information, profiles, preferences, and room membership. |
| rooms | Stores household information, members, join codes, and rent information. |
| tasks | Stores household tasks, assignments, deadlines, and completion information. |
| app_reviews | Stores application ratings and user feedback. |

### Subcollections

| Subcollection | Purpose |
|---|---|
| rooms/{roomId}/messages | Stores messages associated with a household room. |

Firestore document references connect users to rooms, tasks, and reviews.

The application uses Firestore queries to retrieve information associated with the current user and household.

Additional information is available in the [Database Schema](Database-Schema) section.

## Firebase Storage

Firebase Storage is configured to store user-related files, including profile images.

The application's storage structure includes a users directory. User profile documents contain a `photo_url` field that stores the location of the uploaded profile image.

<p align="center">
  <img width="900" alt="Firebase Storage" src="https://github.com/user-attachments/assets/227bfa39-01a8-4a87-8c84-f698ae679f64" />
</p>

## Cloud Functions

Shared Space does not use Firebase Cloud Functions.

The application uses FlutterFlow custom functions, custom actions, and Firebase integrations to handle application logic.

### Custom Functions

| Function | Description |
|---|---|
| `calculateRentPerPerson` | Calculates the individual rent amount based on household rent and membership. |
| `generateRoomCode` | Generates an invitation code for a household room. |
| `getInitials` | Generates initials from a user's name for profile displays. |

### Custom Actions

| Action | Description |
|---|---|
| `updateRoommateRents` | Updates the monthly rent information associated with household members in Firestore. |

## Database Security

Shared Space uses Firestore Security Rules to control database access and determine which operations users are permitted to perform.

Security rules are configured through the Firebase Console under Firestore Database > Rules.

### Users Collection

- Authenticated users can create their own user document.
- Users can read their own profile.
- Users can read profiles associated with the same nonempty room reference.
- Users can write to their own user document.
- Roommates can update another household member's monthly rent amount when membership requirements are satisfied.
- Updated roommate rent amounts must be numeric and nonnegative.

When updating another roommate's rent, the only field permitted to change is:

- `monthly_rent_owed`

### Rooms Collection

- Authenticated users can create household rooms.
- Authenticated users can read room information.
- Current write permissions allow authenticated users to modify and delete room documents.

### Tasks Collection

- Authenticated users can create household tasks.
- Authenticated users can read household tasks.
- Users must satisfy room membership requirements to update or delete a task.

When updating or deleting a task, Firestore verifies that the user's room reference matches the task's room reference and that the user is listed as a member of the associated room.

Task updates are restricted to the following fields:

- `status`
- `updated_at`
- `completed_at`

Accepted task status values include:

- `to_do`
- `in_progress`
- `completed`

The application also filters task queries using the current user's room reference.

### Messages Subcollection

- Current security rules allow public message creation and reading.
- Standard client updates and deletions are restricted.
- The application retrieves messages associated with the current household room.

### App Reviews Collection

- Authenticated users can submit reviews.
- Standard client access to existing reviews is restricted.
- Standard client updates and deletions are restricted.

### Additional Security Configuration

The database includes a FlutterFlow integration access rule that grants database access when the authentication token matches the configured FlutterFlow email condition.

The temporary database-wide development access rule expired on November 25, 2026.

### Future Security Improvements

- Restrict task creation and reading to verified household members.
- Restrict message creation and reading to verified household members.
- Limit room modifications and deletions to authorized users.
- Protect room membership information from unauthorized changes.
- Review database-wide integration permissions.

## Metrics and Analytics

Shared Space uses Firebase Analytics and Cloud Firestore to collect information about user behavior and satisfaction.

### Firebase Analytics

Firebase Analytics records application interactions, including:

- Screen views
- Application sessions
- User engagement
- Navigation interactions
- Login button interactions
- Backend actions

### Analytics Events

| Event | Purpose |
|---|---|
| `screen_view` | Records application screen views. |
| `session_start` | Records application sessions. |
| `user_engagement` | Tracks user engagement. |
| `RoommateButton_navigate_to` | Tracks navigation to the Roommate Directory. |
| `HomeButton_navigate_to` | Tracks navigation to the Home Dashboard. |
| `Button_backend_call` | Tracks backend button interactions. |
| `Login_Button_google_analytics_event` | Tracks login-related interactions. |

### Firestore Feedback Collection

The `app_reviews` collection stores information submitted through the Review page.

The collected information includes:

- User reference
- Satisfaction rating
- Feedback sentiment
- Net Promoter Score response
- Submission timestamp

The application uses the `review_completed` field within the users collection to track review completion.

Additional information about the project's HEART framework, metric collection, and analytics results is available in the [Metrics](Metrics) section.

## Firebase Remote Config

Firebase Remote Config allows developers to modify selected application configurations without requiring users to install a new application version.

### Configured Parameter

| Parameter | Data Type | Purpose |
|---|---|---|
| `login_button_text` | String | Controls the text displayed on the login button. |

The login_button_text parameter uses multiple values and conditions to support A/B testing.

The parameter can be updated when developers want to:

- Test different login button wording.
- Evaluate changes to the authentication experience.
- Compare user interactions between application variations.
- Update selected interface text without releasing a new application version.

<p align="center">
  <img width="900" alt="Firebase Remote Config Parameters" src="https://github.com/user-attachments/assets/e9af3112-c798-4961-8daf-c41ee6bfaea8" />
</p>

## Firebase A/B Testing

Firebase A/B Testing allows developers to compare application variations and determine how design changes affect user interactions.

Firebase Remote Config controls the variations displayed to users, while Firebase Analytics collects information used to evaluate the experiments.

### Running Experiments

The following experiments were displayed as running in Firebase during the December 2026 review.

| Experiment | Platform | Start Date | Users | Status |
|---|---|---|---:|---|
| SharedSpace – login_button_text – Android v2 | Android | November 19, 2026 | 3 | Cannot calculate a p-value |
| SharedSpace – login_button_text – Web | Web | November 9, 2026 | 83 | Results not statistically significant |
| SharedSpace – login_button_text – Android | Android | November 9, 2026 | 0 | Cannot calculate a p-value |

<p align="center">
  <img width="900" alt="Firebase A/B Testing Experiments" src="https://github.com/user-attachments/assets/c0e2a452-4c6c-42cb-a5f6-c398f88def37" />
</p>

These experiments evaluate changes to the login button wording using Firebase Remote Config.

The development team tracks successful logins and login button interactions to evaluate the authentication experience.

The available experiment results do not establish a winning variation.

## Additional A/B Testing Plans

The following experiments were designed by the development team as part of the project's ABTEST.md documentation.

### US1 – One-Screen vs Two-Screen Login and Sign Up

#### Metrics

- Adoption
- Login Button CTR
- Retention

#### Hypothesis

Displaying login and sign-up options on the same screen may reduce confusion and increase account creation completion.

#### Problem

Users may leave the application before completing account creation because navigating between separate login and sign-up screens can make the process more difficult.

#### Experiment

Firebase Remote Config would use a parameter called `single_screen_auth` to control which version of the authentication screen a user sees.

New users would be randomly divided into two equal groups.

Firebase Analytics would track the following events:

- `login_button_tapped`
- `signup_button_tapped`

Successful account creation would also need to be measured to determine signup completion rates.

The experiment would run for at least two weeks.

#### Variations

| Variant | Description |
|---|---|
| A – Control | Login and sign-up options displayed on one screen using tabs. |
| B – Test | Login and sign-up options displayed on separate screens with a link to switch between them. |

#### Evaluation

Signup completion rates, login interactions, and user retention would be compared between both variations to determine which layout provides a better authentication experience.

---

### US2 – Roommate Profile Background Colors

#### A/B Test Name

Roommate Profile Background Color – Different Colors vs. Same Color

#### Metrics

- Happiness
- Engagement
- Adoption
- Retention
- Task Success

#### Hypothesis

Assigning different background colors to roommate profiles may help users distinguish between roommates, improve visual organization, and increase engagement.

#### Problem

Users may have difficulty identifying individual roommates when all roommate profiles use the same background color.

#### Experiment

Firebase Remote Config and Firebase A/B Testing would be used to compare two versions of the roommate directory.

Eligible participants would include authenticated users with at least two roommates.

Users would be randomly assigned to two equal groups and remain in their assigned variation throughout the experiment.

The experiment would run for approximately two weeks or until sufficient interaction data is collected.

#### Variations

| Variant | Description |
|---|---|
| A – Control | All roommate profiles use the same background color. |
| B – Test | Each roommate profile uses a different background color. |

All other profile elements, including text, images, layout, and functionality, would remain identical.

#### Evaluation

The results would be evaluated using:

- User satisfaction
- Roommate profile interactions
- Percentage of users exploring multiple profiles
- Return visits to the roommate directory
- Time and accuracy when identifying a roommate

---

### US3 – Profile Creation Layout Test

#### A/B Test Name

Full Profile Form vs Simplified Profile Form

#### Metrics

- Adoption
- Engagement
- Task Success

#### Hypothesis

Simplifying the profile creation process may encourage more users to complete their profiles. Allowing users to provide additional information later could make the setup process easier.

#### Problem

Some users may skip profile creation because there are too many visible fields to complete.

#### Experiment

Firebase Remote Config would display two different profile creation layouts to new users.

Each variation would be shown to 50% of eligible users.

Firebase Analytics would record when users:

- Open the profile creation page
- Complete their profile
- Skip profile creation

The experiment would run for two weeks.

#### Variations

| Variant | Description |
|---|---|
| A – Control | All profile fields are displayed immediately. |
| B – Test | Required fields are displayed first with an expandable section for optional information. |

#### Evaluation

Profile completion rates would be compared between both variations.

**Profile Completion Rate = (Users Who Complete Their Profile / Users Who Start Profile Creation) × 100**

The results would help determine whether simplifying the profile creation layout improves task success.

---

### US4 – Household Agreement Button Wording

#### Metrics

- Task Success
- Agreement Acceptance Completion Rate

#### Hypothesis

Changing the confirmation button text from Submit to I Agree may increase household agreement acceptance by making the purpose of the button easier to understand.

#### Problem

Users may leave a household agreement without responding because the confirmation button's purpose is unclear.

#### Experiment

Firebase Remote Config and Firebase A/B Testing would randomly divide eligible users into two equal groups.

Participants would include users who belong to a household and have an agreement awaiting their response.

Users would remain in their assigned variation throughout the experiment.

Firebase Analytics would track the following events:

- `agreement_viewed` – Recorded when a user views an agreement they have not accepted.
- `agreement_accepted` – Recorded after an acknowledgment is successfully saved in Firestore.

Events would be associated with the user, session, agreement ID, agreement version, and test variation.

Repeated views of the same agreement version by the same user within a session would count as a single viewing opportunity.

#### Variations

| Element | Variant A | Variant B |
|---|---|---|
| Confirmation Button Text | Submit | I Agree |
| Agreement Content | Identical | Identical |
| Button Color, Size, and Position | Identical | Identical |
| Suggest a Change Option | Available | Available |
| Acceptance Functionality | Identical | Identical |

Only the confirmation button wording would change.

#### Evaluation

**Acceptance Completion Rate = (Viewing Opportunities Resulting in Acceptance During the Same Session / Total Viewing Opportunities) × 100**

The experiment would run for two weeks.

If participation is insufficient to establish a clear result, the findings would be reported as preliminary.

---

[Back to Home](Home)