# Architecture & Design

## Overview

Our web application follows a **4-layer architecture**:

1. **UI Layer** — Client screens and user interfaces
2. **Application Layer** — Workflows and use cases
3. **Domain Layer** — Business logic and system rules
4. **Data Layer** — Database and stored application data

This separation improves system organization, maintainability, and scalability. Each layer depends **only on the layer directly beneath it**: the UI calls the Application Layer, the Application Layer applies Domain rules, and the Domain Layer reads from and writes to the Data Layer. A layer never reaches across or upward, which keeps responsibilities isolated and the system easy to change.

---

## How the Layers Interact

Requests flow **downward** (UI → Application → Domain → Data) and results flow **back upward**. The UI never talks to the database directly, and business rules live only in the Domain Layer, so the same rule is enforced no matter which screen triggers it.

```mermaid
flowchart TD
    U["UI Layer<br/>(Screens / Client)"]
    A["Application Layer<br/>(Flows / Use Cases)"]
    D["Domain Layer<br/>(Business Rules)"]
    DB["Data Layer<br/>(Database )"]

    U -- "1. user action (e.g. 'Register for workshop')" --> A
    A -- "2. orchestrates the flow, calls rules" --> D
    D -- "3. validates & applies business rules" --> DB
    DB -- "4. returns stored / queried data" --> D
    D -- "5. returns rule-checked result" --> A
    A -- "6. returns response / view model" --> U
```

---

<img width="1320" height="1659" alt="System_Architecture_Diagram_Updated" src="https://github.com/user-attachments/assets/311e9ea5-6282-4fca-9fc7-f61b817a3b02" />


---

## Class Diagram (Data Model)


```mermaid
classDiagram
    direction TB

    class User {
        <<abstract>>
        +String id
        +String name
        +String email
        +String phone
        +String role
        +String status
    }

    class Admin {
        +String adminID
        +String userID
    }

    class Participant {
        +String participantID
        +String userID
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
        +String type
        +String status
    }

    class Appointment {
        +String appointmentID
        +String participantID
        +String providerName
        +Date date
        +String startTime
        +String status
    }

    class Registration {
        +String registrationID
        +String participantID
        +String workshopID
        +String status
        +DateTime registrationDate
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

    class CalendarNote {
        +String noteID
        +String participantID
        +String title
        +String content
        +Date date
        +DateTime createdAt
    }

    class CommunityPost {
        +String postID
        +String authorID
        +String title
        +String content
        +DateTime createdAt
    }

    class FormSubmission {
        +String submissionID
        +String fullName
        +String email
        +String phone
        +String status
        +DateTime submittedAt
    }

    class Notification {
        +String messageID
        +String participantID
        +String type
        +String message
        +DateTime date
        +String deliveryStatus
    }

    User <|-- Admin
    User <|-- Participant

    Admin "1" --> "0..*" Workshop : manages
    Admin "1" --> "0..*" Appointment : manages
    Admin "1" --> "0..*" FormSubmission : reviews

    Participant "1" --> "0..*" Registration : makes
    Workshop "1" --> "0..*" Registration : has

    Participant "1" --> "0..*" Appointment : books
    Participant "1" --> "0..*" Request : submits
    Participant "1" --> "0..*" Donation : makes
    Participant "1" --> "0..*" CalendarNote : creates
    Participant "1" --> "0..*" CommunityPost : writes
    Participant "1" --> "0..*" Notification : receives
```


## Entity traceability (table schema ⇄ class diagram)

This mapping guarantees that every entity can be traced consistently across both artifacts.

| Table schema entity | Class | Notes |
|---------------------|-------|-------|
| User | `User` (abstract) | Base entity for all user accounts. |
| Admin | `Admin` | Extends `User` and manages system content, users, events, and appointments. |
| Participant | `Participant` | Extends `User` and represents the main application user. |
| Workshop | `Workshop` | Core service entity representing workshops and events. |
| Registration | `Registration` | Stores participant registrations for workshops and events. |
| Request | `Request` | Stores participant service and support requests. |
| Donation | `Donation` | Stores donation information submitted through the website. |
| Appointment | `Appointment` | Stores participant appointments managed by administrators. |
| CalendarNote | `CalendarNote` | Stores personal notes linked to participant calendar dates. |
| CommunityPost | `CommunityPost` | Stores community posts created by participants. |
| FormSubmission | `FormSubmission` | Stores membership applications and contact form submissions. |
| Notification | `Notification` | Stores system notifications and reminders for participants. |

---

## Key Components

The following table summarizes the key components across all system layers:

| Layer | Components |
|-------|------------|
| **UI Layer** | Home page, Sign in, Sign up, Info, Donations, Contact us, User home, Profile management, Calendar, Personal notes, Events / Workshops, Appointments, Community, Admin dashboard, Manage users, Manage events, Manage appointments, Forms / Requests |
| **Application Layer** | Login flow, Registration flow, Role-based redirection, Profile update flow, Admin dashboard loading, Request workflow, Donation workflow, Notification sending flow, User management flow, Event management flow, Appointment management flow, Event registration flow, Calendar workflow, Community workflow, Personal notes workflow |
| **Domain Layer** | Access Control & Authorization Module, Business Logic Module, Validation & Integrity Module |
| **Data Layer** | User, Admin, Participant, Workshop, Appointment, Registration, Request, Donation, CalendarNote, CommunityPost, FormSubmission, Notification |
---

## Design

The system is centered around the **User** entity, which is extended into two main roles: **Admin** and **Participant**. The **Admin** is responsible for managing users, workshops, appointments, forms, and other administrative content. The **Participant** is the main user of the system and interacts with features such as registering for workshops and events, booking appointments, submitting requests, making donations, creating personal calendar notes, participating in the community, and receiving notifications.

The **Workshop** class represents one of the core services offered by the organization. The relationship between **Participant** and **Workshop** is managed through the **Registration** class, which tracks each participant's registration status.

The **Appointment** class represents one-on-one meetings scheduled for participants, while the **CalendarNote** class allows participants to manage personal notes associated with specific dates. The **CommunityPost** class stores posts shared by participants within the community, encouraging communication and peer support.

The **Notification** class represents system messages sent to participants, such as confirmations, reminders, and important updates. The **FormSubmission** class stores membership applications and contact form submissions received through the public website.

Overall, the design separates responsibilities between user roles, business operations, and participant services, providing a modular, maintainable, and scalable architecture.