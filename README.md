# BudgetWise 
### Personal Budgeting and Expense Tracking Android Application

## Overview

**BudgetWise** is an Android-based personal finance management application developed using Kotlin and Firebase. The application is designed to help users manage their finances by tracking expenses, organising transactions into categories and maintaining better visibility of their spending habits.

The application provides a centralised platform where users can manage their financial information through a mobile interface. By integrating Firebase services, BudgetWise supports user authentication and cloud-based data management.

Developed as an academic software development project, BudgetWise demonstrates practical experience in Android application development, database integration, authentication and mobile application design.

## Features

- **User Authentication:** Firebase Authentication integration for user account management.
- **Expense Management:** Record, manage and organise personal expenses.
- **Expense Categorisation:** Organise expenses into different spending categories.
- **Custom Categories:** Support for managing expense categories.
- **Cloud Database Integration:** Firebase Firestore integration for storing and retrieving application data.
- **Financial Management:** Provides users with a platform to monitor and manage their spending information.
- **Mobile Interface:** Android-based user interface designed for convenient financial management.

## Technology Stack

| Technology | Purpose |
|---|---|
| Kotlin | Primary programming language |
| Android Studio | Android application development environment |
| Firebase Authentication | User authentication and account management |
| Firebase Firestore | Cloud database and data storage |
| XML | Android user interface layouts |
| Gradle | Project configuration and dependency management |

## Application Architecture

BudgetWise uses Android development technologies alongside Firebase services to provide its core functionality.

### 1. Presentation Layer
- Android user interface developed using XML layouts.
- Kotlin-based activities and application components.
- Handles user interactions and navigation.

### 2. Application Logic Layer
- Processes user interactions.
- Handles expense management operations.
- Manages application functionality and data processing.
- Coordinates communication between the application and Firebase.

### 3. Backend and Database Layer
- Firebase Authentication manages user authentication.
- Firebase Firestore provides cloud-based data storage.
- Supports the retrieval, creation, updating and management of application records.

## Development Environment

The application was configured using the following development specifications:

| Configuration | Value |
|---|---|
| Application Name | BudgetWise |
| Package Name | `com.example.budgetwiseapp` |
| Programming Language | Kotlin |
| Platform | Android |
| Compile SDK | 35 |
| Target SDK | 35 |
| Database | Firebase Firestore |
| Authentication | Firebase Authentication |
| Development Environment | Android Studio |

## Installation and Setup

To run BudgetWise locally:

### Prerequisites

- Android Studio
- Android SDK 35
- Kotlin support
- Firebase account
- Android emulator or physical Android device

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/BudgetWise.git
```

### 2. Open the Project

1. Launch Android Studio.
2. Select **Open**.
3. Navigate to the cloned BudgetWise project.
4. Allow Gradle to synchronise the project dependencies.

### 3. Configure Firebase

1. Create a Firebase project through the Firebase Console.
2. Register the Android application using the package name:

   `com.example.budgetwiseapp`

3. Download the `google-services.json` configuration file.
4. Place the configuration file inside the application's `app/` directory.
5. Enable Firebase Authentication and
