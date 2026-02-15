## System Actors
**Primary Actors (Human)**

**Admin (מנהלת עמותה):** The Admin serves as the system's primary manager, responsible for the operational "back-end" of the organization by maintaining workshop schedules through the "Event Management" use case. Beyond basic scheduling, this actor holds the critical responsibility of managing volunteer applications and donor records, while also designing the automated WhatsApp templates and mental health chatbot scripts (ניהול תסריט שיחה) to ensure all automated interactions meet the organization’s professional and sensitive standards.

**Participant (מחלימה):** The Participant is the main beneficiary of the system, interacting with the application to discover and register for recovery workshops (רישום לאירועים) that aid in her healing journey. She manages her own data through the "Personal Area," tracks her participation history, and utilizes the integrated WhatsApp chatbot as a 24/7 tool for conversational mental health support and emotional venting, providing her with immediate accessibility to resources when human staff are unavailable.

**Volunteer / Donor (מתנדבת / תורמת):** This actor represents external supporters who contribute time or financial resources to the nonprofit by engaging with specific entry points of the system. Their primary interactions include filling out detailed volunteer interest forms (מילוי טופס התנדבות) and processing secure financial contributions through the external payment interface, which allows the organization to sustain its operations and expand its reach to more women in recovery.

**Secondary Actors (External Systems)**
**Database (בסיס נתונים):** The Database acts as the system’s persistent storage layer, essential for maintaining all user credentials, workshop availability, and registration records across sessions. Specifically for the mental health chatbot, it serves as the "memory" of the system, logging conversational history so that the AI can provide contextually relevant support based on a participant's past interactions, while also serving as the central repository for the Admin’s reporting tools.

**Monday.com API:** This external project management platform serves as the administrative dashboard for the nonprofit staff, allowing them to track organizational health without needing direct access to the application's raw database. The system automatically syncs high-level data to Monday.com, such as registration counts for upcoming events and new volunteer leads, ensuring the staff can manage the pipeline of supporters and participants in a familiar, centralized workspace.

**WhatsApp API:** Acting as the primary communication gateway, the WhatsApp API facilitates the conversational interface for the mental health chatbot, making support feel like a natural, low-friction chat session for the participant. Additionally, it functions as an automated delivery engine that the system triggers to send essential registration confirmations and 24-hour workshop reminders, directly addressing the organization's goal of reducing administrative overload and missed appointments.

**External Payment System:** This actor is a secure third-party gateway specialized in handling sensitive financial data for one-time or recurring donations. When a donor initiates a transaction, this system manages the encryption and bank-level security required for the payment, ultimately returning a success or failure status to the She-Na system to update the donor's record and notify the organization of the new contribution.

## Use-Case UML

<img width="1514" height="1500" alt="image" src="https://github.com/user-attachments/assets/bae53f86-3f1d-4a7e-ab62-4ca268f7cb82" />

# Use-Case Templates

## Global Use Case:


**Name:** 
Register for Recovery Workshop and Interact with Web Chatbot
**Brief Description:**


**Actors:** 
Primary Actor:

Participant (מחלימה)
Admin (מנהלת עמותה)
Secondary Actors:

Database (בסיס נתונים)
WhatsApp API
Monday.com API
external payment system
**Preconditions:**

-
**Basic Flow:**


**Exception Flows:**

**Postconditions:**
## User Use cases:
