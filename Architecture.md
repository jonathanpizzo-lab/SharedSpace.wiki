## Purpose

Shared Space uses a full-stack architecture that separates the frontend and backend of the application. The frontend handles the user interface, navigation, and user interactions, while the backend handles authentication, database management, storage, security, and analytics.

Separating these responsibilities allows developers to work on different parts of the application independently and makes the application easier to maintain, test, and update.

## Architecture Diagram

```mermaid
flowchart TD
    A[User] --> B[Shared Space Application]
    B --> C[Flutter and Dart Frontend]
    C --> D[Firebase Authentication]
    C --> E[Cloud Firestore]
    C --> F[Firebase Storage]
    C --> G[Firebase Analytics]
    C --> H[Firebase Remote Config]

    E --> I[Users]
    E --> J[Rooms]
    E --> K[Tasks]
    E --> L[App Reviews]

    J --> M[Messages]

    H --> N[Firebase A/B Testing]
    G --> N
```

## Frontend Architecture

The frontend of Shared Space was developed using FlutterFlow, which generates Flutter and Dart code. FlutterFlow allows developers to create application pages, reusable components, custom functions, and actions that handle user interactions.

The application uses conditional navigation, backend queries, form validation, and state management to provide users with information associated with their accounts and household rooms.

### Application Pages

The application contains 11 main pages.

| Page | Description |
|---|---|
| Authenticator_check | Checks authentication status and determines where the user should navigate. |
| LoginPage | Allows users to create an account or sign in. |
| CreateProfilePage | Allows users to create their personal profile. |
| EditProfilePage | Allows users to view and update their profile information. |
| MakeOrJoinRoom | Allows users to create or join a household room. |
| HomeWelcome | Displays the main household dashboard. |
| FinancialsPage | Allows users to manage monthly rent information. |
| RoomChat | Allows users to communicate through a group chat. |
| RoommateDirectory | Displays household members and the room join code. |
| TasksPage | Allows users to create, manage, and complete household tasks. |
| ReviewPage | Collects user satisfaction ratings and feedback. |

### Reusable Components

Reusable components help maintain a consistent appearance throughout the application and reduce repeated development work.

| Component | Purpose |
|---|---|
| NavigationBar | Provides navigation between the main application pages. |
| BottomNav components | Provide reusable bottom navigation layouts. |
| BottomNavChild components | Provide individual elements within bottom navigation layouts. |
| NavItem components | Represent individual navigation options. |
| Button components | Provide reusable application buttons. |
| TextField components | Provide reusable input fields. |
| TopBar components | Provide consistent page headers. |
| CreateTaskSheet | Allows users to create household tasks. |
| UpdateTaskSheet | Allows users to update or delete household tasks. |
| EditMonthlyRent | Allows users to edit monthly rent information. |
| RenameRoomSheet | Allows users to update the household room name. |

### Navigation Bar

The application uses a reusable navigation bar to allow users to switch between the main household features.

The navigation bar contains the following destinations:

- Home
- Roommates
- Roomchat
- Tasks
- Financials
- Profile

The currently selected page is highlighted to help users identify their location within the application.

### Custom Functions

Custom functions are used to perform calculations and generate information needed by the application.

| Function | Purpose |
|---|---|
| calculateRentPerPerson | Calculates the amount of rent owed per roommate. |
| generateRoomCode | Generates a household join code. |
| getInitials | Generates initials from a user's name for profile displays. |

### Custom Actions

| Action | Purpose |
|---|---|
| updateRoommateRents | Updates the monthly rent amounts associated with household members. |

### State Management

Shared Space uses FlutterFlow's state management features to control application behavior.

Examples include:

- Tracking the currently selected navigation item
- Managing form input
- Selecting task statuses
- Managing lifestyle preferences
- Controlling conditional visibility
- Displaying information retrieved from Firestore

## Backend Architecture

Shared Space uses Firebase as its backend infrastructure. Firebase provides services that allow the application to authenticate users, store application data, manage files, and collect analytics.

### Firebase Authentication

- Handles account creation and login.
- Authenticates users through email and password.
- Assigns each user a unique identification number (UID).
- Maintains authentication sessions.

### Cloud Firestore

Cloud Firestore is a NoSQL cloud database that stores application information in collections and documents.

The following collections and subcollections are used:

- users
- rooms
- messages
- tasks
- app_reviews

Document references establish relationships between users, rooms, tasks, and reviews.

### Firebase Storage

Firebase Storage provides file storage for user-related content. The application includes a users storage directory and a photo_url field within user documents.

### Firebase Analytics

Firebase Analytics collects information about user interactions, application navigation, screen views, and engagement.

### Firebase Remote Config

Firebase Remote Config allows developers to modify selected application configurations without requiring a new application release.

### Firebase A/B Testing

Firebase A/B Testing allows developers to compare different variations of application features and evaluate their effectiveness using collected metrics.

## Frontend and Backend Communication

When a user interacts with the application, FlutterFlow actions communicate with Firebase services to retrieve, create, update, or delete information.

### Example 1 – Profile Creation

1. The user enters their personal information.
2. The application validates the required fields.
3. The user selects Complete Profile.
4. FlutterFlow updates the user's Firestore document.
5. The profile_completed field is set to true.
6. The application continues through the room membership process.

### Example 2 – Task Completion

1. The user selects an existing household task.
2. The UpdateTaskSheet component opens.
3. The user changes the task status to Completed.
4. The user selects Save Changes.
5. Firestore Security Rules validate the request.
6. Firestore updates the task status and timestamps.
7. The task appears under the Completed category.

### Example 3 – Household Communication

1. The user opens the Room Chat page.
2. The application retrieves messages associated with the current room.
3. The user enters and sends a message.
4. The message, sender name, and timestamp are stored in Firestore.
5. The application displays the updated conversation.

---

[Back to Home](Home)