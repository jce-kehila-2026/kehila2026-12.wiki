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
Enable participants to discover and register for recovery workshops, interact with a web-based chatbot for questions and support, and provide admins with an easy-to-use web system that simplifies updating content and managing events. The new platform replaces the old website, which was difficult for staff to use and update, reducing administrative workload while integrating external systems such as WhatsApp, Monday.com, Database, and Payment services.

**Name:** 
Register for Recovery Workshop and Interact with Web Chatbot
**Brief Description:**
The Participant registers for a recovery workshop and can interact with the web chatbot to ask questions or receive guidance. At the same time, the new web system solves the organization’s operational problem by providing staff with an easier and more flexible interface to manage workshops, chatbot scripts, and communication, replacing the old difficult-to-maintain website.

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
* Workshops exist and are maintained by the Admin through the new web interface.
* Chatbot scripts were configured by the Admin.
* Participant has access to the web application.
* Database connection is active.
* WhatsApp templates exist for confirmations and reminders.
* The new web system replaces the old hard-to-manage website.
-
**Basic Flow:**
* Participant enters the new web platform.

* Participant browses available recovery workshops.
* Participant enters the new web platform.

* Participant browses available recovery workshops.

* Participant may open the web chatbot and ask questions.

* Chatbot retrieves relevant information from the Database and responds.

* Participant selects a workshop and submits registration details.

* System validates the information.

* System stores registration and chatbot interaction history in the Database.

* System sends a confirmation message using WhatsApp API.

* System syncs registration data to Monday.com for staff tracking.

* Admin can easily update workshops and chatbot scripts through the new web interface.
* Participant may open the web chatbot and ask questions.

* Chatbot retrieves relevant information from the Database and responds.

* Participant selects a workshop and submits registration details.

* System validates the information.

* System stores registration and chatbot interaction history in the Database.

* System sends a confirmation message using WhatsApp API.

* System syncs registration data to Monday.com for staff tracking.

* Admin can easily update workshops and chatbot scripts through the new web interface.

**Exception Flows:**
E1: Workshop is unavailable → system blocks registration.

E2: Participant enters invalid or incomplete data → system requests correction.

E3: Chatbot cannot retrieve information → chatbot provides fallback response.

E4: WhatsApp API fails → confirmation message marked pending.

E5: Database failure → registration or chat history is not saved.
**Postconditions:**
## User Use cases:
* Registration is saved in the Database.

* Chatbot conversation is stored for future context.

* Participant receives or is queued to receive WhatsApp confirmation.

* Admin can view updated registration data through Monday.com.

* Staff can manage workshops and chatbot content through an easy-to-use interface that replaces the old website.