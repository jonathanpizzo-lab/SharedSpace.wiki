## Purpose

Shared Space uses Cloud Firestore, a NoSQL cloud database, to store and manage application data.

Information is organized into collections, documents, and subcollections. Document references establish relationships between users, household rooms, tasks, and application reviews.

The database contains four top-level collections and a messages subcollection within each household room.

## Database Diagram

```mermaid
flowchart TD
    A[users] -->|room_ref| B[rooms]
    B -->|members| A
    B -->|created_by| A
    B -->|Subcollection| C[messages]

    D[tasks] -->|room_ref| B
    D -->|assigned_to| A
    D -->|created_by| A

    E[app_reviews] -->|user_ref| A
```

## Collections and Documents

### Users Collection

**Collection Name:** users

**Document Path:** `users/{uid}`

**Purpose:** Stores account information, personal profiles, lifestyle preferences, room membership, and individual rent information.

**Document ID:** The unique identification number associated with the user's Firebase Authentication account.

#### Fields and Data Types

| Field Name | Data Type | Description |
|---|---|---|
| email | String | User's email address |
| display_name | String | User's displayed name |
| photo_url | Image Path | User's profile image path |
| uid | String | Unique user identification |
| created_time | DateTime | Account creation date |
| phone_number | String | User's phone number |
| age | Integer | User's age |
| gender | String | User's gender |
| occupation | String | User's occupation |
| bio | String | Personal biography |
| early_bird | Boolean | Early morning preference |
| pet_friendly | Boolean | Pet preference |
| non_smoker | Boolean | Smoking preference |
| frequent_guest | Boolean | Guest preference |
| profile_completed | Boolean | Indicates profile completion |
| profile_setup_seen | Boolean | Indicates whether profile setup has been seen |
| room_ref | Document Reference (rooms) | User's current room |
| review_completed | Boolean | Indicates review completion |
| monthly_rent_owed | Double | Individual monthly rent amount |

### Rooms Collection

**Collection Name:** rooms

**Document Path:** `rooms/{roomId}`

**Purpose:** Stores information about each household, its members, and shared rent information.

**Document ID:** A unique document identifier associated with each room.

#### Fields and Data Types

| Field Name | Data Type | Description |
|---|---|---|
| room_name | String | Name of the household |
| created_by | Document Reference (users) | User who created the room |
| members | List of Document References (users) | Members of the household |
| join_code | String | Code used to join the household |
| created_time | DateTime | Room creation date |
| monthly_rent | Double | Total monthly household rent |
| rent_per_person | Double | Calculated rent per roommate |

### Messages Subcollection

**Subcollection Name:** messages

**Document Path:** `rooms/{roomId}/messages/{messageId}`

**Purpose:** Stores messages associated with a specific household room.

**Document ID:** A unique document identifier associated with each message.

#### Fields and Data Types

| Field Name | Data Type | Description |
|---|---|---|
| message | String | Message content |
| sender_name | String | Name of the message sender |
| created_at | DateTime | Date and time the message was created |

### Tasks Collection

**Collection Name:** tasks

**Document Path:** `tasks/{taskId}`

**Purpose:** Stores household tasks, assignments, deadlines, and completion information.

**Document ID:** A unique document identifier associated with each household task.

#### Fields and Data Types

| Field Name | Data Type | Description |
|---|---|---|
| title | String | Task title |
| description | String | Task description |
| room_ref | Document Reference (rooms) | Room associated with the task |
| assigned_to | Document Reference (users) | User assigned to the task |
| created_by | Document Reference (users) | User who created the task |
| status | String | Current task status |
| due_date | DateTime | Task deadline |
| created_at | DateTime | Task creation timestamp |
| updated_at | DateTime | Most recent update timestamp |
| completed_at | DateTime | Task completion timestamp |

#### Task Status Values

| Database Value | Display Name | Description |
|---|---|---|
| to_do | To Do | Task has not been started |
| in_progress | In Progress | Task is currently being worked on |
| completed | Completed | Task has been completed |

When a task is marked as completed, the completed_at field records the completion timestamp. When a completed task is moved back to In Progress, the completion timestamp is cleared.

### App Reviews Collection

**Collection Name:** app_reviews

**Document Path:** `app_reviews/{reviewId}`

**Purpose:** Stores user satisfaction ratings and feedback about the application.

**Document ID:** A unique document identifier associated with each review.

#### Fields and Data Types

| Field Name | Data Type | Description |
|---|---|---|
| user_ref | Document Reference (users) | User submitting the review |
| satisfaction_rating | Integer | User satisfaction rating |
| feedback_sentiment | String | User feedback sentiment |
| created_at | DateTime | Review submission timestamp |
| nps_score | Double | User recommendation score |

## Database Relationships

### Users and Rooms

A user references their current household through the `room_ref` field. A room stores a list of user document references in the `members` field.

This establishes a relationship where one household room can contain multiple users.

### Rooms and Messages

Each room can contain a `messages` subcollection. Messages are stored under the corresponding room document.

This allows messages to be organized according to their associated household.

### Users and Tasks

Each task contains an `assigned_to` reference and a `created_by` reference.

These references identify the roommate responsible for the task and the user who created it.

A user can create or be assigned multiple tasks.

### Rooms and Tasks

Each task contains a `room_ref` field that associates the task with a specific household room.

A household room can have multiple tasks associated with it.

### Users and Reviews

Each review contains a `user_ref` field that identifies the user who submitted the review.

The `review_completed` field within the user document helps the application track whether a user has already completed a review.

## Database Queries

### Recent Tasks

The Home Dashboard retrieves the three most recently created household tasks.

- Filter tasks using the current user's room reference.
- Order tasks by `created_at` in descending order.
- Limit the results to three documents.

### Task Categories

The Tasks page retrieves tasks based on the selected category.

- Filter tasks using the current user's room reference.
- Filter tasks by the selected task status.
- Display an empty state when no matching tasks are available.

### Roommates

The Roommate Directory and Home Dashboard retrieve users associated with the current user's household room.

### Household Activity

The Home Dashboard retrieves the latest household message associated with the current room.

The household activity section uses conditional visibility to hide the section when no messages are available.

## JSON Schema

The following JSON schemas describe the structure and data types of documents within the Firestore database.

Firestore document references are represented as document paths in JSON. DateTime values are represented as date-time strings, while Double values are represented as numbers.

### Users

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "User",
  "description": "Schema for user documents in Firestore",
  "type": "object",
  "properties": {
    "email": {
      "description": "User's email address",
      "type": "string",
      "format": "email"
    },
    "display_name": {
      "description": "User's displayed name",
      "type": "string"
    },
    "photo_url": {
      "description": "Path to the user's profile image",
      "type": "string"
    },
    "uid": {
      "description": "Unique user identification",
      "type": "string"
    },
    "created_time": {
      "description": "Account creation timestamp",
      "type": "string",
      "format": "date-time"
    },
    "phone_number": {
      "description": "User's phone number",
      "type": "string"
    },
    "age": {
      "description": "User's age",
      "type": "integer"
    },
    "gender": {
      "description": "User's gender",
      "type": "string"
    },
    "occupation": {
      "description": "User's occupation",
      "type": "string"
    },
    "bio": {
      "description": "User's personal biography",
      "type": "string"
    },
    "early_bird": {
      "description": "Early morning preference",
      "type": "boolean"
    },
    "pet_friendly": {
      "description": "Pet preference",
      "type": "boolean"
    },
    "non_smoker": {
      "description": "Smoking preference",
      "type": "boolean"
    },
    "frequent_guest": {
      "description": "Guest preference",
      "type": "boolean"
    },
    "profile_completed": {
      "description": "Indicates whether profile creation is complete",
      "type": "boolean"
    },
    "profile_setup_seen": {
      "description": "Indicates whether profile setup has been seen",
      "type": "boolean"
    },
    "room_ref": {
      "description": "Reference to the user's household room",
      "type": ["string", "null"],
      "pattern": "^rooms/[^/]+$"
    },
    "review_completed": {
      "description": "Indicates whether a review has been completed",
      "type": "boolean"
    },
    "monthly_rent_owed": {
      "description": "Individual monthly rent amount",
      "type": "number"
    }
  }
}
```

### Rooms

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Room",
  "description": "Schema for household room documents in Firestore",
  "type": "object",
  "properties": {
    "room_name": {
      "description": "Name of the household room",
      "type": "string"
    },
    "created_by": {
      "description": "Reference to the user who created the room",
      "type": "string",
      "pattern": "^users/[^/]+$"
    },
    "members": {
      "description": "List of household member references",
      "type": "array",
      "items": {
        "type": "string",
        "pattern": "^users/[^/]+$"
      }
    },
    "join_code": {
      "description": "Code used to join the household",
      "type": "string"
    },
    "created_time": {
      "description": "Room creation timestamp",
      "type": "string",
      "format": "date-time"
    },
    "monthly_rent": {
      "description": "Total monthly household rent",
      "type": "number"
    },
    "rent_per_person": {
      "description": "Calculated rent per household member",
      "type": "number"
    }
  }
}
```

### Messages

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Message",
  "description": "Schema for household message documents in Firestore",
  "type": "object",
  "properties": {
    "message": {
      "description": "Content of the message",
      "type": "string"
    },
    "sender_name": {
      "description": "Name of the message sender",
      "type": "string"
    },
    "created_at": {
      "description": "Message creation timestamp",
      "type": "string",
      "format": "date-time"
    }
  }
}
```

### Tasks

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Task",
  "description": "Schema for household task documents in Firestore",
  "type": "object",
  "properties": {
    "title": {
      "description": "Title of the household task",
      "type": "string"
    },
    "description": {
      "description": "Additional task information",
      "type": "string"
    },
    "room_ref": {
      "description": "Reference to the associated room",
      "type": "string",
      "pattern": "^rooms/[^/]+$"
    },
    "assigned_to": {
      "description": "Reference to the assigned roommate",
      "type": "string",
      "pattern": "^users/[^/]+$"
    },
    "created_by": {
      "description": "Reference to the task creator",
      "type": "string",
      "pattern": "^users/[^/]+$"
    },
    "status": {
      "description": "Current task status",
      "type": "string",
      "enum": [
        "to_do",
        "in_progress",
        "completed"
      ]
    },
    "due_date": {
      "description": "Task deadline",
      "type": "string",
      "format": "date-time"
    },
    "created_at": {
      "description": "Task creation timestamp",
      "type": "string",
      "format": "date-time"
    },
    "updated_at": {
      "description": "Most recent task update",
      "type": "string",
      "format": "date-time"
    },
    "completed_at": {
      "description": "Task completion timestamp",
      "type": ["string", "null"],
      "format": "date-time"
    }
  }
}
```

### App Reviews

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "App Review",
  "description": "Schema for application review documents in Firestore",
  "type": "object",
  "properties": {
    "user_ref": {
      "description": "Reference to the user submitting the review",
      "type": "string",
      "pattern": "^users/[^/]+$"
    },
    "satisfaction_rating": {
      "description": "User satisfaction rating",
      "type": "integer"
    },
    "feedback_sentiment": {
      "description": "User feedback sentiment",
      "type": "string"
    },
    "created_at": {
      "description": "Review submission timestamp",
      "type": "string",
      "format": "date-time"
    },
    "nps_score": {
      "description": "User recommendation score",
      "type": "number",
      "minimum": 0,
      "maximum": 10
    }
  }
}
```

---

[Back to Home](Home)