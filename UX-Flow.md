## Purpose

The purpose of the Shared Space user experience is to provide users with a simple and organized way to manage household responsibilities, communicate with roommates, and access household information.

The application guides users through account creation, profile setup, and room membership before providing access to the main household features.

## Wireframes

The following wireframes illustrate the layout and structure of the application screens. They show the placement of navigation elements, input fields, buttons, and other interface components.

### Authentication and Setup

- Login
- Authentication Check
- Create Profile
- Make or Join Room

<p align="center">
  <img width="900" alt="Authentication and Setup Wireframes" src="https://github.com/user-attachments/assets/3e725836-944d-4f57-9d45-0f026e05b28d" />
</p>

### Household Management

- Home Dashboard
- Roommate Directory
- Room Chat
- Tasks

<p align="center">
  <img width="900" alt="Household Management Wireframes" src="https://github.com/user-attachments/assets/e512c804-b9bb-4117-945d-190bffd10685" />
</p>

### Financials and Account Management

- Financials
- Edit Profile
- Review

<p align="center">
  <img width="900" alt="Financials and Account Management Wireframes" src="https://github.com/user-attachments/assets/cb8d34ca-8034-4202-b1a1-5c187f17b326" />
</p>

## Original Design Mockups

The following mockups represent the initial design of Shared Space. These designs were used to plan the layout, navigation, and functionality of the application.

During development, some design elements and features were modified to accommodate implementation changes and improve the user experience.

<p align="center">
  <img width="1100" alt="Original Shared Space Design Mockups" src="https://github.com/user-attachments/assets/63701126-f6a0-475c-9b2d-2d86e9c733ce" />
</p>

## Application Screens

### Login and Sign Up Page

The Login page allows users to sign into an existing account or create a new account using their email address and password. Users can switch between Login and Sign Up using tabs.

<p align="center">
  <img width="300" alt="Login Page" src="https://github.com/user-attachments/assets/6ffbd4f0-833b-481d-9202-d0563aa09e17" />
</p>

### Authentication Check

The authentication check determines whether a user is authenticated and directs them through the appropriate application flow.

<p align="center">
  <img width="300" alt="Authentication Check" src="https://github.com/user-attachments/assets/29abb29e-4ce2-453a-a274-503f114285e6" />
</p>

### Create Profile Page

The Create Profile page allows users to enter personal information and customize their lifestyle preferences.

Users can enter the following information:

- Full Name
- Age
- Gender
- Occupation
- Biography
- Profile Picture
- Lifestyle Preferences

Users can select Complete Profile to save their information or Skip for Now to complete their profile later.

<p align="center">
  <img width="300" alt="Create Profile Page" src="https://github.com/user-attachments/assets/807f012c-d37e-4a22-bc54-64d344ef04c2" />
</p>

### Make or Join Room Page

The Make or Join Room page allows users to create a new household room or join an existing room using a six-digit invitation code.

<p align="center">
  <img width="300" alt="Make or Join Room Page" src="https://github.com/user-attachments/assets/d4dc4e7e-fab3-4145-a9ba-5c7f54cd0779" />
</p>

### Home Dashboard

The Home Dashboard provides an overview of the user's household.

The dashboard includes:

- Household room name
- Roommates
- Recent tasks
- Household activity
- Navigation bar

Users can select View All to access the complete household task list.

<p align="center">
  <img width="300" alt="Home Dashboard" src="https://github.com/user-attachments/assets/fa49d462-a209-45ca-b178-9b62dcbded30" />
</p>

### Roommate Directory

The Roommate Directory displays members associated with the user's household. Users can view their roommates and access the household join code.

<p align="center">
  <img width="300" alt="Roommate Directory" src="https://github.com/user-attachments/assets/7476ef94-022a-4802-bf05-cf611efbf37d" />
</p>

### Room Chat

The Room Chat page allows household members to communicate through a shared messaging system.

Messages display the sender's name, message content, and timestamp.

<p align="center">
  <img width="300" alt="Room Chat" src="https://github.com/user-attachments/assets/0bab8f95-4d90-4e25-896f-0a98174e4336" />
</p>

### Tasks Page

The Tasks page allows users to create and manage household responsibilities.

Tasks are organized into three categories:

- To Do
- In Progress
- Completed

Users can select Add Task to create a task or select an existing task to update its status or delete it.

<p align="center">
  <img width="300" alt="Tasks Page" src="https://github.com/user-attachments/assets/5b9a04f6-5795-4b7e-9697-9fd8415da599" />
</p>

### Financials Page

The Financials page displays household rent information, including the total monthly rent and individual roommate rent amounts.

Users can access the monthly rent editing component to update rent information.

<p align="center">
  <img width="300" alt="Financials Page" src="https://github.com/user-attachments/assets/cd9d18bb-e959-4be3-80b6-44027f8cf7fc" />
</p>

### Edit Profile Page

The Edit Profile page allows users to view and modify previously saved profile information.

Users can update their personal information, profile picture, and lifestyle preferences. Users can also access the Sign Out option from this page.

<p align="center">
  <img width="300" alt="Edit Profile Page" src="https://github.com/user-attachments/assets/f8bd28a6-c8ac-4b26-8c3e-391e20a7324c" />
</p>

### Review Page

The Review page allows users to provide feedback about their experience with Shared Space.

Users can provide:

- A satisfaction rating
- Positive, neutral, or negative feedback
- A recommendation score

Users can submit their review or skip the review process.

<p align="center">
  <img width="300" alt="Review Page" src="https://github.com/user-attachments/assets/25a70879-dbd3-4b6c-bdc1-918565fa77aa" />
</p>

## App Screen Flow

The following flowchart illustrates how users navigate through Shared Space, beginning with authentication and continuing through the main household features.

### Flowchart Description

**Starting Point**

Users begin by signing into an existing account or creating a new account.

**Profile Setup**

The application checks whether the user has completed their profile. Users can complete their profile or skip the setup process.

**Room Membership**

The application checks whether the user belongs to a household room. Users without a room must create or join one before accessing the household dashboard.

**Main Navigation**

Users can navigate between Home, Roommates, Room Chat, Tasks, Financials, and Profile through the shared navigation bar.

**Additional Interactions**

Users can create and update tasks, rename a room, edit monthly rent, and update profile information through their associated pages and components.

**Sign Out**

Users can begin the sign-out process through the Edit Profile page and may be presented with the Review page.

### Screen Flow Diagram

```mermaid
flowchart TD
    A[Login / Sign Up] --> B[Authentication Check]
    B --> C{Profile Completed?}
    C -->|No| D[Create Profile]
    C -->|Yes| E{Has a Room?}
    D -->|Complete or Skip| E
    E -->|No| F[Make or Join Room]
    E -->|Yes| G[Home Dashboard]
    F --> G
    G --> H[Navigation Bar]
    G -.-> R[Rename Room]

    H --> I[Roommate Directory]
    H --> J[Room Chat]
    H --> K[Tasks]
    H --> L[Financials]
    H --> M[Edit Profile]

    K -.-> N[Create Task]
    K -.-> O[Update or Delete Task]
    L -.-> P[Edit Monthly Rent]
    M -->|Sign Out| Q[Review Page]
    Q -->|Submit or Skip| A
```

### Diagram Legend

- Solid lines represent navigation between screens.
- Dotted lines represent bottom sheets or additional components.
- Diamonds represent conditional decisions.

---

[Back to Home](Home)