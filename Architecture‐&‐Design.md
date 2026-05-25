# Architecture & Design

## Overview

Our web application follows a **4-layer architecture**:

1. **UI Layer** — Client screens and user interfaces
2. **Application Layer** — Workflows and use cases
3. **Domain Layer** — Business logic and system rules
4. **Data Layer** — Database, stored records, and external synchronization (Monday.com)

This separation improves system organization, maintainability, and scalability. Each layer depends **only on the layer directly beneath it**: the UI calls the Application Layer, the Application Layer applies Domain rules, and the Domain Layer reads from and writes to the Data Layer. A layer never reaches across or upward, which keeps responsibilities isolated and the system easy to change.

---

## How the Layers Interact

Requests flow **downward** (UI → Application → Domain → Data) and results flow **back upward**. The UI never talks to the database directly, and business rules live only in the Domain Layer, so the same rule is enforced no matter which screen triggers it.

```mermaid
flowchart TD
    U["UI Layer<br/>(Screens / Client)"]
    A["Application Layer<br/>(Flows / Use Cases)"]
    D["Domain Layer<br/>(Business Rules)"]
    DB["Data Layer<br/>(Database + Monday.com Sync)"]

    U -- "1. user action (e.g. 'Register for workshop')" --> A
    A -- "2. orchestrates the flow, calls rules" --> D
    D -- "3. validates & applies business rules" --> DB
    DB -- "4. returns stored / queried data" --> D
    D -- "5. returns rule-checked result" --> A
    A -- "6. returns response / view model" --> U
```

### Worked example — "Participant registers for a workshop"

This single use case shows data crossing all four layers and coming back:

| Step | Layer | What happens |
|------|-------|--------------|
| 1 | **UI** | Participant taps **Register** on the *Requests* / workshop screen. |
| 2 | **Application** | The **Registration flow** receives the action and coordinates the steps below. |
| 3 | **Domain** | The **Access Control Module** confirms the user is an authenticated Participant; the **Business Logic Module** checks the workshop has not reached `maxCapacity` and the participant is not already registered. |
| 4 | **Data** | A new `Registration` row is written and the record is queued for **Monday.com sync**. |
| 5 | **Domain → Application** | The success result (and any rule failure, e.g. *"workshop full"*) is passed back up. |
| 6 | **Application → UI** | The **Notification sending flow** triggers a WhatsApp confirmation, and the UI shows a success or error message. |

Because the capacity rule lives in the Domain Layer, it is enforced identically whether registration is triggered from the user screen, the admin dashboard, or an automated sync — there is one source of truth.

---

## UI Layer (Client / Screens)

The UI Layer represents all user-facing screens and interfaces. It allows users and administrators to interact with the system and perform actions. It contains **22 screens** grouped by role:

| Group | Screens |
|-------|---------|
| **Public / Guest** | Splash screen, Sign in, Sign up, Info, Donations, Contact us |
| **Participant** | User home, Personal data, Chatbot, Requests, Preferences |
| **Admin** | Admin dashboard, Manage users, Manage donations, Manage requests, Manage content |
| **Super Admin** | Super admin dashboard, Manage admins, Permissions, System settings, WhatsApp templates, Notification templates |

---

## Application Layer (Flows / Use Cases)

The Application Layer manages system workflows and coordinates actions between the UI and the business logic. It contains **13 flows**:

Login flow, Registration flow, Role-based redirection, Profile update flow, Chatbot flow, Request workflow, Donation workflow, Admin dashboard loading, User management flow, Admin management flow, Permission assignment flow, Settings update flow, and Notification sending flow.

Each flow is *stateless orchestration only* — it sequences calls to the Domain Layer but contains no business rules of its own.

---

## Domain Layer (Business Logic & Rules)

The Domain Layer contains the core business rules that control how the system behaves. Rather than fragmenting these into many single-purpose rule sets, the logic is organized into **three cohesive modules**. This keeps related rules together, reduces duplication, and makes the system easier to maintain.

### 1. Access Control & Authorization Module
Governs *who* can do *what*.
- User role definitions (user / admin / super admin)
- Authentication rules (login, credentials, sessions)
- Access control rules (which roles may reach which resources)
- Permission rules and admin / super-admin privilege rules

### 2. Business Logic Module
Governs *how core operations behave*.
- Request rules (service / support requests)
- Registration & workshop rules (capacity, eligibility, status transitions)
- Donation rules
- Chatbot rules (script matching, response selection)
- Notification rules (when and how notifications are sent)
- System settings rules (operational configuration)

### 3. Validation & Integrity Module
Governs *data correctness*.
- Profile validation rules
- Contact / form validation rules
- Data integrity rules (referential integrity, constraints, sync consistency)

### Consolidation map (14 → 3)

The previous design listed 14 separate rule modules. They map onto the three modules above as follows, with no loss of coverage:

| Previous rule module | Consolidated into |
|----------------------|-------------------|
| User role rules | Access Control & Authorization |
| Access control rules | Access Control & Authorization |
| Authentication rules | Access Control & Authorization |
| Permission rules | Access Control & Authorization |
| Admin privilege rules | Access Control & Authorization |
| Super admin privilege rules | Access Control & Authorization |
| Request rules | Business Logic |
| Donation rules | Business Logic |
| Chatbot rules | Business Logic |
| Notification rules | Business Logic |
| System settings rules | Business Logic |
| Profile validation rules | Validation & Integrity |
| Contact form rules | Validation & Integrity |
| Data integrity rules | Validation & Integrity |

---

## Data Layer

The Data Layer is responsible for storing and managing all system data. It ensures data persistence and efficient retrieval across the application, and synchronizes selected records with **Monday.com**.

> **Naming note (single source of truth):** The data model uses **one consistent set of entity names** across both the table schema below and the class diagram. Key decisions:
> - Workshop participation is always called **`Registration`** (the older "Appointments / Sessions" table has been renamed). A 1-on-1 session versus a group workshop is distinguished by the `type` field on `Workshop`, not by a separate entity.
> - **`Request`** means a **participant's service / support request** to the organization (not a volunteer application) and now appears in *both* models.
> - **`Admin`** is a single entity; `permissions` is an attribute on it (there is no separate "Permissions" table).

### Table schema

| Entity | Attributes |
|--------|------------|
| **User** | `id (int, PK)`, `name (varchar)`, `email (varchar)`, `password (varchar)`, `role (enum: user/admin/super admin)`, `phone (varchar)`, `personalInfo (text)` |
| **Admin** | `adminID (int, PK)`, `userID (int, FK → User)`, `permissions (text)` |
| **Participant** | `participantID (int, PK)`, `userID (int, FK → User)`, `whatsAppSubscribed (boolean)`, `emergencyNumber (varchar)`, `type (varchar)` |
| **Workshop** | `workshopID (int, PK)`, `name (varchar)`, `date (date)`, `duration (varchar)`, `maxCapacity (int)`, `location (varchar)`, `type (varchar)` |
| **Registration** | `registrationID (int, PK)`, `participantID (int, FK)`, `workshopID (int, FK)`, `status (varchar)`, `registrationDate (date)` |
| **Request** | `requestID (int, PK)`, `participantID (int, FK)`, `type (varchar)`, `status (varchar)`, `date (datetime)` |
| **Donation** | `donationID (int, PK)`, `participantID (int, FK, nullable)`, `amount (decimal)`, `donorName (varchar)`, `date (date)`, `paymentMethod (varchar)` |
| **ChatbotScript** | `scriptID (int, PK)`, `promptContent (text)`, `response (text)`, `trigger (varchar)`, `lastModifiedBy (int, FK → Admin)` |
| **ChatbotHistory** | `chatID (int, PK)`, `participantID (int, FK)`, `messageContent (text)`, `timestamp (datetime)` |
| **Notification** | `messageID (int, PK)`, `participantID (int, FK)`, `type (varchar)`, `message (text)`, `date (datetime)`, `deliveryStatus (varchar)` |
| **MondaySyncData** | `recordID (int, PK)`, `entityType (varchar)`, `syncedStatus (boolean)`, `lastSyncDate (datetime)` |

---

## Class Diagram (Data Model)

The diagram below uses the **same entity names** as the table schema above. It renders directly in the GitHub wiki; a high-resolution image (`class_diagram.png`) is committed alongside this page as a fallback.

```mermaid
classDiagram
    direction TB

    class User {
        <<abstract>>
        +String id
        +String name
        +String email
        +String password
        +String phone
        +String role
    }
    class Admin {
        +String adminID
        +String permissions
    }
    class Participant {
        +String participantID
        +Boolean whatsAppSubscribed
        +String emergencyNumber
        +String type
    }
    class Workshop {
        +String workshopID
        +String name
        +Date date
        +String duration
        +int maxCapacity
        +String location
    }
    class Registration {
        +String registrationID
        +String participantID
        +String workshopID
        +String status
        +Date registrationDate
    }
    class Request {
        +String requestID
        +String participantID
        +String type
        +String status
        +DateTime date
    }
    class Donation {
        +String donationID
        +String participantID
        +Decimal amount
        +String donorName
        +Date date
        +String paymentMethod
    }
    class ChatbotScript {
        +String scriptID
        +String promptContent
        +String response
        +String trigger
        +String lastModifiedBy
    }
    class ChatbotHistory {
        +String chatID
        +String participantID
        +String messageContent
        +DateTime timestamp
    }
    class Notification {
        +String messageID
        +String participantID
        +String type
        +String message
        +DateTime date
        +String deliveryStatus
    }
    class MondaySyncData {
        +String recordID
        +String entityType
        +Boolean syncedStatus
        +DateTime lastSyncDate
    }

    User <|-- Admin
    User <|-- Participant

    Admin "1" --> "0..*" Workshop : manages
    Admin "1" --> "0..*" ChatbotScript : maintains
    Participant "1" --> "0..*" Registration : makes
    Workshop "1" --> "0..*" Registration : has
    Participant "1" --> "0..*" Request : submits
    Participant "1" --> "0..*" Donation : makes
    Participant "1" --> "0..*" ChatbotHistory : has
    Participant "1" --> "0..*" Notification : receives
    Registration ..> MondaySyncData : syncs
    Donation ..> MondaySyncData : syncs
```

![Shena Class Diagram](class_diagram.png)

### Entity traceability (table schema ⇄ class diagram)

This mapping guarantees that every entity can be traced consistently across both artifacts.

| Table schema entity | Class | Notes |
|---------------------|-------|-------|
| User | `User` (abstract) | Base entity for all accounts |
| Admin | `Admin` | Extends `User`; `permissions` is an attribute (no separate table) |
| Participant | `Participant` | Extends `User` |
| Workshop | `Workshop` | Core service; `type` distinguishes group vs. 1-on-1 |
| Registration *(was "Appointments / Sessions")* | `Registration` | Join between Participant and Workshop |
| Request | `Request` | Participant service/support request — now present in both models |
| Donation | `Donation` | `participantID` nullable for anonymous donations |
| ChatbotScript | `ChatbotScript` | Admin-defined responses |
| ChatbotHistory | `ChatbotHistory` | Stored conversations |
| Notification | `Notification` | WhatsApp / in-app messages |
| MondaySyncData | `MondaySyncData` | External sync tracking |

---

## Key Components

The following table summarizes the key components across all system layers:

| Layer | Components |
|-------|------------|
| **UI Layer** | Splash screen, Sign in, Sign up, Info, Donations, Contact us, User home, Personal data, Chatbot, Requests, Preferences, Admin dashboard, Manage users, Manage donations, Manage requests, Manage content, Super admin dashboard, Manage admins, Permissions, System settings, WhatsApp templates, Notification templates |
| **Application Layer** | Login flow, Registration flow, Role-based redirection, Profile update flow, Chatbot flow, Request workflow, Donation workflow, Admin dashboard loading, User management flow, Admin management flow, Permission assignment flow, Settings update flow, Notification sending flow |
| **Domain Layer** | **Access Control & Authorization Module**, **Business Logic Module**, **Validation & Integrity Module** (see Domain Layer section for the rules consolidated into each) |
| **Data Layer** | User, Admin, Participant, Workshop, Registration, Request, Donation, ChatbotScript, ChatbotHistory, Notification, MondaySyncData |

---

## Design

The system is centered around the **User** entity, which is extended into two main roles: **Admin** and **Participant**. The Admin is responsible for managing system content, including workshops and chatbot scripts; each admin can manage multiple workshops and chatbot scripts. The Participant is the main user of the system and interacts with features such as registering for workshops, submitting requests, making donations, communicating with the chatbot, and receiving notifications. A participant can have multiple registrations, requests, donations, chatbot messages, and notifications.

The **Workshop** class represents the core service offered by the organization. The relationship between Participant and Workshop is managed through the **Registration** class, which tracks each participant's enrolment and status.

The chatbot functionality is divided into two parts: **ChatbotScript**, which defines the predefined responses managed by the admin, and **ChatbotHistory**, which stores the actual conversation between the participant and the chatbot.

The **Notification** class represents messages sent to participants, such as confirmations and reminders, with their delivery status tracked for WhatsApp integration. The **MondaySyncData** entity records the synchronization state of registrations and donations with Monday.com.

Overall, the design separates responsibilities between user roles, system operations, and communication features, providing a clear and maintainable structure.
