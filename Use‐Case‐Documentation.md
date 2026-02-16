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

## Use Case 1:


**Name:**  Event Registration

**Brief Description:** The survivor can register for events available on the website, view event details, and cancel registration for events she has already registered for. The events appear and are updated in her personal calendar.


**Actors:** Survivors

**Preconditions:**
 
• The survivor is logged into her personal area.

 • There is an event open for registration that has not yet reached the maximum number of participants.

**Basic Flow:** 
1. The survivor enters the “Available Events” page.

2. The system displays a list of available events.

3. The survivor selects an event and views its details.

4. The survivor clicks the “Register for Event” button.

5. The system checks availability and verifies that the survivor is not already registered.

6. The system registers the survivor for the event.

7. The system displays a confirmation message.

8. The event is added to the survivor’s personal calendar.

**Alternative Flow:**   Cancel Event Registration

1. The survivor enters her personal calendar or the “My Events” page.

2. The survivor selects an event she is registered for.

3. The survivor clicks “Cancel Registration.”

4. The system removes the registration and updates the personal calendar.


**Exception Flows:**

• Event is Full
If the event has reached the maximum number of participants, the system displays a message indicating that no spots are available.

• Survivor Already Registered
If the survivor attempts to register for an event she is already registered for, the system displays an appropriate message and prevents duplicate registration.

• Attempt to Cancel an Event That Has Already Started
If the survivor attempts to cancel registration for an event that has already started, the system displays an error message and prevents the cancellation.

• System Failure
In the case of a technical issue or system error, a general error message is displayed to the user.

**Postconditions:**
1. The registration or cancellation is saved in the database.

2. The survivor’s personal calendar is updated according to the action performed.



## Use Case 2:


**Name:**  Appointment Scheduling

**Brief Description:** The survivor can schedule, update, or cancel an appointment with a psychologist, therapist, or for using the computer room. The system confirms the appointment and updates the personal calendar.


**Actors:** Survivors, Database (DB)

**Preconditions:**
 
• The survivor is logged into her personal area.

• Available appointment slots exist in the system.

**Basic Flow:** 
1. The survivor enters the “Appointment Scheduling” page.

2. The system displays available appointment types (psychologist, therapist, computer room).

3. The survivor selects the appointment type, date, and time.

4. The survivor confirms the appointment.

5. The system saves the appointment and displays a confirmation message via WhatsApp.

6. The appointment is added to the survivor’s personal calendar.

**Alternative Flow:** 
• Cancel Appointment:

1. The survivor enters her personal calendar.

2. She selects an existing appointment.

3. She clicks “Cancel Appointment.”

4. The system cancels the appointment and updates the calendar.

• Update Appointment:

1. The survivor selects an existing appointment.

2. She chooses a new date or time.

3. The system updates the appointment and displays a confirmation.

**Exception Flows:**

• Selected Date Unavailable:
If no availability exists for the selected date or time, the system displays an appropriate message to the user.

• Attempt to Cancel a Past Appointment:
If the survivor attempts to cancel an appointment that has already taken place, the system displays an error message and prevents the cancellation.

• System Failure:
In case of a technical issue or general system error, a general error message is displayed to the user

**Postconditions:**
1. The appointment is successfully saved, updated, or canceled.

2. The personal calendar is updated accordingly.

## Use Case 1:


**Name:**  Event Registration

**Brief Description:** The survivor can register for events available on the website, view event details, and cancel registration for events she has already registered for. The events appear and are updated in her personal calendar.


**Actors:** Survivors

**Preconditions:**
 
• The survivor is logged into her personal area.

 • There is an event open for registration that has not yet reached the maximum number of participants.

**Basic Flow:** 
1. The survivor enters the “Available Events” page.

2. The system displays a list of available events.

3. The survivor selects an event and views its details.

4. The survivor clicks the “Register for Event” button.

5. The system checks availability and verifies that the survivor is not already registered.

6. The system registers the survivor for the event.

7. The system displays a confirmation message.

8. The event is added to the survivor’s personal calendar.

**Alternative Flow:**   Cancel Event Registration

1. The survivor enters her personal calendar or the “My Events” page.

2. The survivor selects an event she is registered for.

3. The survivor clicks “Cancel Registration.”

4. The system removes the registration and updates the personal calendar.


**Exception Flows:**

• Event is Full
If the event has reached the maximum number of participants, the system displays a message indicating that no spots are available.

• Survivor Already Registered
If the survivor attempts to register for an event she is already registered for, the system displays an appropriate message and prevents duplicate registration.

• Attempt to Cancel an Event That Has Already Started
If the survivor attempts to cancel registration for an event that has already started, the system displays an error message and prevents the cancellation.

• System Failure
In the case of a technical issue or system error, a general error message is displayed to the user.

**Postconditions:**
1. The registration or cancellation is saved in the database.

2. The survivor’s personal calendar is updated according to the action performed.

## Use Case 1:


**Name:**  Event Registration

**Brief Description:** The survivor can register for events available on the website, view event details, and cancel registration for events she has already registered for. The events appear and are updated in her personal calendar.


**Actors:** Survivors

**Preconditions:**
 
• The survivor is logged into her personal area.

 • There is an event open for registration that has not yet reached the maximum number of participants.

**Basic Flow:** 
1. The survivor enters the “Available Events” page.

2. The system displays a list of available events.

3. The survivor selects an event and views its details.

4. The survivor clicks the “Register for Event” button.

5. The system checks availability and verifies that the survivor is not already registered.

6. The system registers the survivor for the event.

7. The system displays a confirmation message.

8. The event is added to the survivor’s personal calendar.

**Alternative Flow:**   Cancel Event Registration

1. The survivor enters her personal calendar or the “My Events” page.

2. The survivor selects an event she is registered for.

3. The survivor clicks “Cancel Registration.”

4. The system removes the registration and updates the personal calendar.


**Exception Flows:**

• Event is Full
If the event has reached the maximum number of participants, the system displays a message indicating that no spots are available.

• Survivor Already Registered
If the survivor attempts to register for an event she is already registered for, the system displays an appropriate message and prevents duplicate registration.

• Attempt to Cancel an Event That Has Already Started
If the survivor attempts to cancel registration for an event that has already started, the system displays an error message and prevents the cancellation.

• System Failure
In the case of a technical issue or system error, a general error message is displayed to the user.

**Postconditions:**
1. The registration or cancellation is saved in the database.

2. The survivor’s personal calendar is updated according to the action performed.

## Use Case 3:


**Name:**  Chatbot Conversation

**Brief Description:** The survivor engages in a conversation with a chatbot within the website, which provides general emotional support, calming tools, assistance with organizing thoughts, and suggestions for questions that can be asked during a visit to a doctor or therapist in preparation for a meeting or examination.

**Actors:** Survivors, Database (DB)

**Preconditions:**
 
• The survivor is on the website.

• The chat window is available for use.

**Basic Flow:** 
1. The survivor clicks the button to open the chat.

2. The system opens the chat window and displays a fixed avatar.

3. The system displays a welcome message explaining the chatbot’s role.

4. The system presents ready-made conversation suggestions (e.g., preparing for a doctor’s visit, recommended questions).

5. The survivor selects a suggestion or types a free-text message.

6. The chatbot processes the request and returns a supportive response with practical suggestions.

1. The survivor may continue the conversation or close the chat window.The survivor clicks the button to open the chat.

2. The system opens the chat window and displays a fixed avatar.

3. The system displays a welcome message explaining the chatbot’s role.

4. The system presents ready-made conversation suggestions (e.g., preparing for a doctor’s visit, recommended questions).

5. The survivor selects a suggestion or types a free-text message.

6. The chatbot processes the request and returns a supportive response with practical suggestions.

7. The survivor may continue the conversation or close the chat window.ر

**Alternative Flow:**  
• Selecting a Ready-Made Suggestion:

The survivor selects one of the displayed suggestions, and the chatbot returns content tailored to the chosen topic.

• Copying Content:

The survivor chooses to copy a list of questions or a summary provided by the chatbot.

**Exception Flows:**

• Technical Issue in the Chat:
In case of a technical malfunction, the system displays an error message and suggests trying again later.

• Sensitive or Urgent Content:
In case of an unusual or urgent request, the chatbot displays a general message and refers the survivor to contact a professional or the organization.

**Postconditions:**
1. The survivor receives general support, suggestions, or tools for organizing her thoughts.

2. No sensitive personal information from the conversation is stored (in accordance with the privacy policy).
## User Use cases:
