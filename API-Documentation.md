## Purpose

This section documents the external Web APIs, request and response formats, authentication methods, and custom cloud functions associated with Shared Space.

## API Endpoints

Shared Space does not use external Web API calls or custom HTTP endpoints.

The application uses FlutterFlow's built-in Firebase integrations to handle authentication, database operations, file storage, and analytics.

### Firebase Integrations

| Service | Purpose |
|---|---|
| Firebase Authentication | Handles account creation, login, and authentication sessions. |
| Cloud Firestore | Stores and retrieves application data. |
| Firebase Storage | Provides file storage. |
| Firebase Analytics | Collects application usage information. |
| Firebase Remote Config | Controls application configuration parameters. |
| Firebase A/B Testing | Compares application variations. |

## Request and Response Formats

Shared Space does not require custom HTTP request methods, headers, parameters, or response bodies.

Application data is retrieved and updated through Firebase integrations and Firestore document operations.

### Database Operations

- Create Document
- Read Document
- Update Document
- Delete Document
- Query Collection

The application's document structures and JSON schemas are documented in the [Database Schema](Database-Schema) section.

## Authentication

Shared Space uses Firebase Authentication with email and password authentication.

Firebase assigns authenticated users a unique identification number (UID). The application uses authenticated user information to retrieve account information and evaluate Firestore Security Rules.

No separate third-party Web API credentials are required.

## Cloud Functions

Shared Space does not use Firebase Cloud Functions.

Application functionality is handled through FlutterFlow actions, custom Dart functions, custom actions, and Firebase integrations.

## Example Database Interaction

When a user creates a household task:

1. The user enters the task information.
2. FlutterFlow retrieves the authenticated user's information.
3. The application associates the task with the user's household room.
4. Firestore evaluates the database security rules.
5. A new document is created in the tasks collection.
6. The application retrieves and displays the updated task list.

---

[Back to Home](Home)