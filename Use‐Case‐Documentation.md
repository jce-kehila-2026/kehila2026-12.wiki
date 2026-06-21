## System Actors
**Primary Actors (Human)**

**Admin (מנהלת עמותה):** The Admin serves as the system's primary manager, responsible for the operational "back-end" of the organization by maintaining workshop schedules through the "Event Management" use case. Beyond basic scheduling, this actor holds the critical responsibility of managing volunteer applications and donor records,to ensure all automated interactions meet the organization’s professional and sensitive standards.

**Participant (מחלימה):** The Participant is the main beneficiary of the system, interacting with the application to discover and register for recovery workshops (רישום לאירועים) that aid in her healing journey. She manages her own data through the "Personal Area," tracks her participation history

**Volunteer / Donor (מתנדבת / תורמת):** This actor represents external supporters who contribute time or financial resources to the nonprofit by engaging with specific entry points of the system. Their primary interactions include filling out detailed volunteer interest forms (מילוי טופס התנדבות) and processing secure financial contributions through the external payment interface, which allows the organization to sustain its operations and expand its reach to more women in recovery.

**Secondary Actors (External Systems)**
**Database (בסיס נתונים):** The Database acts as the system’s persistent storage layer, essential for maintaining all user credentials, workshop availability, and registration records across sessions.


**External Payment System:** This actor is a secure third-party gateway specialized in handling sensitive financial data for one-time or recurring donations. When a donor initiates a transaction, this system manages the encryption and bank-level security required for the payment, ultimately returning a success or failure status to the She-Na system to update the donor's record and notify the organization of the new contribution.

## Use-Case UML

<img width="1514" height="1500" alt="image" src="https://github.com/user-attachments/assets/bae53f86-3f1d-4a7e-ab62-4ca268f7cb82" />

# Use-Case Templates:


--------------------------------------------------------- Use Case 1: -----------------------------------------------------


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


--------------------------------------------------------- Use Case 2: -----------------------------------------------------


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

5. The appointment is added to the survivor’s personal calendar.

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


--------------------------------------------------------- Use Case 3: -----------------------------------------------------


**Name:** Event Management

**Brief Description:** The system administrator (Admin) manages all events in the system, including creating, updating, and deleting events. All events are stored in the database and displayed to users in their personal area.

**Actors:** System Administrator (Admin), Database (DB)

**Preconditions:**
 
• The administrator is logged into the system with management privileges.

• The database is active and available.

**Basic Flow:** 
1. The administrator enters the “Event Management” page.

2. The system displays a list of existing events.

3. The administrator selects the option “Add New Event.”

4. The administrator enters event details (name, date, time, location, description, etc.).

5. The administrator confirms the creation of the event.

6. The system saves the event in the database.

7. The event appears in the list of available events for users.

**Alternative Flow:** 
• Update Event:

1. The administrator selects an existing event.

2. The administrator updates the event details.

3. The system saves the changes in the database.

• Delete Event:

1. The administrator selects an existing event.

2. The administrator confirms deletion of the event.

3. The system removes the event from the database and from users’ view.

**Exception Flows:**

• Missing or Invalid Data:
If invalid or incomplete data is entered, the system displays an error message and does not save the event.

• Database Failure:
In case of a technical issue, the system displays a general error message.

**Postconditions:**
1. The event is successfully saved, updated, or deleted in the database.

2. The list of events available to users is updated accordingly.


--------------------------------------------------------- Use Case 4: -----------------------------------------------------


**Name:** Membership Application Form Submission

**Brief Description:** Any person who wishes to join the organization as a volunteer or therapist fills out a membership application form on the website. The data is stored in the database and forwarded for review and approval by the system administrator.

**Actors:** Donor/Volunteer, Database (DB)

**Preconditions:**
 
• The user is on the organization’s website.

• The membership application form is available for completion.

**Basic Flow:** 
1.The user selects the option “Join the Organization.”

2. The system displays the membership application form.

3. The user selects the type of application (Volunteer / Therapist).

4. The user fills in the required personal and professional details.

5. The user confirms submission of the form.

6. The system saves the data in the database.

7. The system displays a confirmation message acknowledging receipt of the application.

**Alternative Flow:** 
• Edit Form Before Submission:

The user returns to edit the information before submitting the form.

**Exception Flows:**

• Missing Required Fields:
If the form is incomplete, the system displays a message requesting completion of the required fields.

• Invalid Data:
If incorrect data is entered, the system displays an error message.

• Technical Failure:
In case of a system malfunction, a general error message is displayed.
**Postconditions:**
1. The membership application form is saved in the database.

2. The application is forwarded to the system administrator for review and approval.

## User Use cases:
