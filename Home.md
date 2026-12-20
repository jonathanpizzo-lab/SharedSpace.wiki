# Overview

## Project Name

### Shared Space

<p align="center">
  <img width="400" alt="Shared Space Logo" src="https://github.com/user-attachments/assets/b979a5d2-36d3-4227-90db-143b509ced72" />
</p>

## Table of Contents

- [Overview](Home)
- [Architecture](Architecture)
- [UX Flow](UX-Flow)
- [Database Schema](Database-Schema)
- [Metrics](Metrics)
- [API Documentation](API-Documentation)
- [Backend Services](Backend-Services)

## Purpose

Shared Space is a mobile application designed to make living with roommates easier by providing a central location where users can communicate, organize household responsibilities, and manage shared living expenses.

The goal of Shared Space is to improve communication, organization, and accountability between roommates while reducing confusion about household responsibilities and financial commitments.

## Brief Description

Shared Space allows users to create an account, customize their profiles, and create or join a household room using a six-digit join code. Once users become members of a room, they can access a shared dashboard, communicate through a group chat, manage household tasks, view roommate information, and keep track of monthly rent.

The application was developed using FlutterFlow and Firebase as part of the CSC 305 Mobile Application Development course.

## Main Features

### Account Creation and Authentication

- Email and password registration
- User login and logout
- User authentication through Firebase
- Automatic navigation based on authentication, profile completion, and room membership

### Profile Management

- Create and edit personal profiles
- Customize profile pictures
- Display user initials
- Enter personal information such as name, age, gender, occupation, and biography
- Customize lifestyle preferences
- Option to skip profile creation and complete it later

### Lifestyle Preferences

- Early Bird
- Pet Friendly
- Non-smoker
- Frequent Guest

### Room Management

- Create a household room
- Generate a six-digit join code
- Join an existing room
- View household members
- Customize the household room name

### Home Dashboard

- Display household information
- View current roommates
- Display the three most recently created household tasks
- Access the complete household task list
- Display recent household activity
- Access application features through the navigation bar

### Household Task Management

- Create household tasks
- Assign tasks to roommates
- Add task descriptions and due dates
- Update task statuses
- Delete household tasks
- Organize tasks into To Do, In Progress, and Completed categories
- Display empty states when no tasks are available

### Roommate Directory

- View roommates associated with the current household
- Display roommate information
- Access the household join code

### Household Communication

- Send and receive household messages
- Display message sender information
- Store message timestamps
- Display recent household messages on the home dashboard

### Financial Management

- Set and edit monthly household rent
- Calculate rent per roommate
- Display individual rent amounts
- Update roommate rent information

### User Feedback

- Collect user satisfaction ratings
- Collect positive, neutral, or negative feedback
- Collect Net Promoter Score (NPS) responses
- Track review completion
- Allow users to skip the review process

## Technologies Used

### Frontend

- Flutter framework
- Dart programming language
- FlutterFlow for application development
- Reusable UI components
- Custom Dart functions and actions
- Page and component state management
- Conditional visibility and navigation

### Backend

- Firebase Authentication for user authentication
- Cloud Firestore for database management
- Firebase Storage for file storage
- Firestore Security Rules for database permissions

### Analytics and Testing

- Firebase Analytics for tracking user interactions
- Firebase A/B Testing for comparing application variations
- Firebase Remote Config for controlling application configurations
- FlutterFlow Test Pilot for automated testing

### Development Tools

- Git for version control
- GitHub for repository management and collaboration
- GitHub Projects for Agile project management
- GitHub Wiki for developer documentation
- Firebase Console for backend management
