---

---
## Overview

Our web application follows a 4-layer architecture:

1. UI Layer: Client screens and user interfaces
2. Application Layer: Workflows and use cases
3. Domain Layer: Business logic and system rules
4. Data Layer: Database, stored records, and external synchronization

This separation improves system organization, maintainability, and scalability.

## UI Layer (Client / Screens)

The UI Layer represents all user-facing screens and interfaces. It allows users and administrators to interact with the system and perform actions.

<img width="600" height="400" alt="WhatsApp Image 2026-04-24 at 3 00 59 PM (1)" src="https://github.com/user-attachments/assets/e06fccdf-af38-42e6-b842-0e4a37dd2314" />

## Application Layer (Flows / Use Cases)

The Application Layer manages system workflows and coordinates actions between the UI and business logic.

<img width="600" height="400" alt="WhatsApp Image 2026-04-25 at 2 26 28 PM" src="https://github.com/user-attachments/assets/6294d1ea-e3d1-4330-92ab-c0d0522b2a6e" />


## Domain Layer (Business Logic & Rules)

The Domain Layer contains the core business rules and logic that control how the system behaves.

<img width="600" height="400" alt="WhatsApp Image 2026-04-25 at 2 28 58 PM" src="https://github.com/user-attachments/assets/9baa97b6-fc42-47dc-b025-a1b896aad96e" />


## Data Layer

The Data Layer is responsible for storing and managing all system data. It ensures data persistence and efficient retrieval across the application.


<img width="1000" height="500" alt="WhatsApp Image 2026-04-25 at 2 28 57 PM" src="https://github.com/user-attachments/assets/ceb486ad-97ae-4521-b9d7-f1d0ffaa409f" />


## Key Components

The following table summarizes the key components across all system layers:

| Layer | Components |
|------|-----------|
| UI Layer | Splash screen, Sign in, Sign up, Info, Donations, Contact us, User home, Personal data, Chatbot, Requests, Preferences, Admin dashboard, Manage users, Manage donations, Manage requests, Manage content, Super admin dashboard, Manage admins, Permissions, System settings, WhatsApp templates, Notification templates |
| Application Layer | Login flow, Registration flow, Role-based redirection, Profile update flow, Chatbot flow, Request workflow, Donation workflow, Admin dashboard loading, User management flow, Admin management flow, Permission assignment flow, Settings update flow, Notification sending flow |
| Domain Layer | User role rules, Access control rules, Authentication rules, Profile validation rules, Request rules, Donation rules, Contact form rules, Chatbot rules, Admin privilege rules, Super admin privilege rules, Permission rules, System settings rules, Notification rules, Data integrity rules |
| Data Layer | Users, Requests, Appointments, Donations, Messages, Admins & Permissions, Content, Notifications |

## Design
The system is centered around the User entity, which is extended into two main roles: Admin and Participant.
The Admin is responsible for managing system content, including workshops and chatbot scripts. Each admin can manage multiple workshops and chatbot rules.
The Participant represents the main user of the system and interacts with different features such as registering for workshops, receiving notifications, and communicating with the chatbot. A participant can have multiple registrations, chatbot messages, and notifications.
The Workshop class represents the core service offered by the organization. The relationship between Participant and Workshop is managed through the Registration class, which tracks user participation and status.

The chatbot functionality is divided into two parts:
ChatbotScript, which defines the predefined responses managed by the admin
ChatbotHistory, which stores the actual conversation between the participant and the chatbot

The Notification class represents messages sent to participants, such as confirmations and reminders.
Overall, the design separates responsibilities between user roles, system operations, and communication features, providing a clear and maintainable structure.

<img width="1455" height="500" alt="image" src="https://github.com/user-attachments/assets/3696b268-d667-4af8-9a2d-20f3830f3036" />
---
