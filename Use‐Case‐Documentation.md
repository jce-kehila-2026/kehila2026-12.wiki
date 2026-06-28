## System Actors

**Primary Actors (Human)**

**Admin (מנהלת עמותה):** The Admin is the system's primary manager. She manages the organization's operational work, including workshop schedules through the Event Management use case. She is also responsible for reviewing membership applications and managing donor records so that the organization's activities meet its professional and sensitive standards.

**Participant (מחלימה):** The Participant is the main beneficiary of the system. She uses the application to discover and register for recovery workshops (רישום לאירועים), schedule appointments, view her registrations, and cancel registrations or appointments when permitted. Her registered events and appointments are shown in her personal calendar.

**Volunteer / Donor (מתנדבת / תורמת):** This actor represents external supporters who contribute time or financial resources to the nonprofit. Their current interactions include submitting a volunteer or donation contact form (מילוי טופס התנדבות) and viewing the organization's bank details. A production external credit-card payment connection is planned but is not yet configured.

**Secondary Actors (External Systems)**

**Database (בסיס נתונים):** The Database is the system's persistent storage layer. It stores user credentials, event information, workshop availability, appointment slots, membership applications, and registration records across sessions.

**External Payment System:** This planned secondary actor is a secure third-party payment gateway for card donations. It will handle sensitive financial information outside She-Na. The current project contains a placeholder payment link, so a production redirect and payment-result connection are future scope.

## Use-Case UML

<img width="1514" height="1500" alt="Use-case UML diagram" src="https://github.com/user-attachments/assets/bae53f86-3f1d-4a7e-ab62-4ca268f7cb82" />

# Use-Case Templates:

--------------------------------------------------------- Use Case 1: -----------------------------------------------------

**Name:** Event Registration

**Brief Description:** A Participant can view available events, open an event's details, register for an event, and cancel an existing registration. Registered events appear in her personal calendar.

**Actors:** Participant, Database (DB)

**Preconditions:**

* The Participant is logged into her personal area.
* An event is open for registration.
* The event has not reached its maximum number of participants.

**Basic Flow:**

1. The Participant enters the Available Events page.
2. The system displays the available events.
3. The Participant selects an event and views its details.
4. The Participant selects Register for Event.
5. The system checks that a place is available and that the Participant is not already registered.
6. The system saves the registration.
7. The system displays a confirmation message.
8. The event appears in the Participant's personal calendar.

**Alternative Flow: Cancel Event Registration**

1. The Participant enters her personal calendar or registered events area.
2. She selects an event for which she is registered.
3. She selects Cancel Registration.
4. The system removes the registration and updates her personal calendar.

**Exception Flows:**

* **Event is Full:** If the event has reached its maximum number of participants, the system explains that no places are available and does not create a registration.
* **Participant is Already Registered:** If the Participant is already registered for the event, the system prevents a duplicate registration and displays an appropriate message.
* **Event Has Already Started:** If the Participant tries to cancel an event that has already started, the system displays an error and does not cancel the registration.
* **System Failure:** If a technical error occurs, the system displays a general error message and does not confirm the action.

**Postconditions:**

1. The registration or cancellation is stored in the Database.
2. The Participant's personal calendar reflects the completed action.

--------------------------------------------------------- Use Case 2: -----------------------------------------------------

**Name:** Appointment Scheduling

**Brief Description:** A Participant can choose a provider and room, book an available appointment, or cancel an existing appointment. To change an appointment, she cancels the current booking and selects a new available provider, date, or time. The system updates her personal calendar.

**Actors:** Participant, Database (DB)

**Preconditions:**

* The Participant is logged into her personal area.
* Available appointment slots exist in the system.

**Basic Flow:**

1. The Participant enters the Appointment Scheduling page.
2. The system displays the available appointment services.
3. The Participant selects a service and provider.
4. The system displays the provider's room, available dates, and available times.
5. The Participant selects a date and time.
6. The Participant confirms the appointment.
7. The system saves the appointment.
8. The appointment appears in the Participant's personal calendar.

**Alternative Flow: Cancel Appointment**

1. The Participant enters her personal calendar.
2. She selects an existing appointment.
3. She selects Cancel Appointment.
4. The system cancels the appointment and updates her calendar.

**Alternative Flow: Change Appointment**

1. The Participant selects and cancels an existing appointment when cancellation is allowed.
2. She returns to the appointment service.
3. She selects a new available provider, date, or time.
4. The system saves a new confirmed booking and updates her personal calendar.

**Exception Flows:**

* **Selected Slot is Unavailable:** If the selected date or time is no longer available, the system displays an appropriate message and does not save the appointment.
* **Appointment Has Already Taken Place:** If the Participant tries to cancel a past appointment, the system displays an error and does not cancel it.
* **System Failure:** If a technical error occurs, the system displays a general error message and does not confirm the action.

**Postconditions:**

1. The appointment is saved, updated, or cancelled in the Database.
2. The Participant's personal calendar reflects the completed action.

--------------------------------------------------------- Use Case 3: -----------------------------------------------------

**Name:** Event Management

**Brief Description:** The Admin manages events in the system by creating, updating, and deleting them. Event information is stored in the Database and displayed to Participants when it is available.

**Actors:** Admin, Database (DB)

**Preconditions:**

* The Admin is logged into the system with management privileges.
* The Database is available.

**Basic Flow:**

1. The Admin enters the Event Management page.
2. The system displays the existing events.
3. The Admin selects Add New Event.
4. The Admin enters the event details, including its name, date, time, location, and description.
5. The Admin confirms the new event.
6. The system validates and saves the event in the Database.
7. The event appears in the event list available to Participants.

**Alternative Flow: Update Event**

1. The Admin selects an existing event.
2. The Admin changes its details.
3. The system validates and saves the changes.
4. The updated information appears to Participants.

**Alternative Flow: Delete Event**

1. The Admin selects an existing event.
2. The Admin confirms that the event should be deleted.
3. The system removes the event from the Database and from the Participant view.

**Exception Flows:**

* **Missing or Invalid Data:** If required information is missing or invalid, the system displays an error and does not save the event.
* **Database Failure:** If the Database is unavailable or another technical error occurs, the system displays a general error message.

**Postconditions:**

1. The event is created, updated, or deleted in the Database.
2. The event list shown to Participants reflects the completed action.

--------------------------------------------------------- Use Case 4: -----------------------------------------------------

**Name:** Participant Membership Application Form Submission

**Brief Description:** A woman who wishes to join the She-Na Participant community can complete a membership application on the public website. The system stores the application and makes it available to the Admin for review and approval.

**Actors:** Participant / Survivor, Admin, Database (DB)

**Preconditions:**

* The applicant is on the organization's public website.
* The membership application form is available.

**Basic Flow:**

1. The applicant selects Join the Organization.
2. The system displays the membership application form.
3. The applicant enters the required personal, contact, and membership information.
4. The applicant confirms and submits the form.
5. The system validates and saves the application with New status in the Database.
6. The system displays a confirmation that the application was received.
7. The application becomes available to the Admin for review.

**Alternative Flow: Edit Form Before Submission**

1. Before submitting the form, the applicant returns to a previous field or section.
2. The applicant changes the information.
3. The applicant continues with the normal submission flow.

**Exception Flows:**

* **Missing Required Fields:** If required information is missing, the system asks the applicant to complete it and does not submit the form.
* **Invalid Data:** If information is invalid, the system displays an appropriate validation message and does not submit the form.
* **Technical Failure:** If a technical error occurs, the system displays a general error message and does not confirm the submission.

**Postconditions:**

1. The membership application is stored in the Database.
2. The application is available to the Admin for review and approval.

--------------------------------------------------------- Use Case 5: -----------------------------------------------------

**Name:** Participant Account Registration and Activation

**Brief Description:** A new Participant account is created after the Admin approves a membership application. The account receives a temporary password that must be changed at the first login. A user who signs in successfully with Google can also receive a Participant profile automatically.

**Actors:** Participant / Survivor, Admin, Database (DB)

**Preconditions:**

* A membership application with a valid email address exists, or the user has a valid Google account.
* The email address is not already connected to another Firebase account when the Admin creates the account.

**Basic Flow:**

1. The applicant submits a membership application.
2. The Admin reviews and approves the application.
3. The system creates a Participant authentication account with a temporary password.
4. The system creates the Participant profile using information from the approved application.
5. The system marks the application as approved and links it to the new account.
6. The system sends the login details by email when the email service is configured, or displays them to the Admin for secure sharing.
7. The Participant signs in with the temporary password.
8. The system requires the Participant to choose a new password before opening the personal area.

**Alternative Flow: Registration Through Google Sign-In**

1. The user selects Continue with Google on the login page.
2. The External Google authentication window verifies the account.
3. If the account is not an Admin account, the system creates or updates a Participant profile.
4. The system opens the Participant personal area.

**Exception Flows:**

* **Email Already in Use:** The system does not create another account and informs the Admin.
* **Missing or Invalid Email:** The system does not create the account until a valid email is available.
* **Approval Email Failure:** The account remains approved and the temporary password is displayed to the Admin for secure manual sharing.
* **Google Sign-In Failure:** The system displays an authentication error and does not create a Participant profile.
* **Database or Authentication Failure:** The system displays an error and does not confirm account activation.

**Postconditions:**

1. A new Participant account and profile exist, or an existing Google-authenticated profile is updated.
2. An approved account can access the Participant area after completing any required password change.

--------------------------------------------------------- Use Case 6: -----------------------------------------------------

**Name:** User Login

**Brief Description:** An Admin or Participant signs in with email and password or with Google. The system identifies the user's role and opens the correct area.

**Actors:** Admin, Participant / Survivor, Database (DB)

**Preconditions:**

* The user has a valid authentication account.
* The user's account is active.

**Basic Flow:**

1. The user opens the Login page.
2. The user enters an email address and password.
3. The system verifies the credentials.
4. The system reads the user's role and account status.
5. An Admin is directed to the Admin Dashboard, and a Participant is directed to the personal area.

**Alternative Flow: Google Login**

1. The user selects Continue with Google.
2. Google verifies the user's identity.
3. The system resolves the user's role and opens the appropriate area.

**Alternative Flow: Temporary Password**

1. An approved Participant signs in with the temporary password.
2. The system directs her to the Set Password page.
3. She creates a new password and continues to the personal area.

**Exception Flows:**

* **Invalid Credentials:** The system displays an error and keeps the user on the Login page.
* **Inactive Account:** The system blocks access and asks the user to contact the organization.
* **Google Popup Closed or Blocked:** The system does not sign the user in and displays an appropriate message when needed.
* **Unauthorized Google Domain:** The system displays an authorization message and does not complete Google login.
* **Too Many Attempts:** Authentication temporarily rejects the request and the system informs the user.

**Postconditions:**

1. The authenticated user has an active session.
2. The user is directed to the area allowed by her role.

--------------------------------------------------------- Use Case 7: -----------------------------------------------------

**Name:** User Logout

**Brief Description:** A signed-in Admin or Participant ends the current session and leaves the protected area.

**Actors:** Admin, Participant / Survivor

**Preconditions:**

* The user is signed in.

**Basic Flow:**

1. The user selects Logout from the sidebar or account area.
2. The system ends the Firebase authentication session.
3. The system clears session-specific access information.
4. Protected pages are no longer available without another login.

**Alternative Flow:**

* If the user opens a protected route after logout, the system redirects her to the Login page.

**Exception Flows:**

* **Logout Failure:** If authentication cannot end the session, the system does not confirm logout and the user may try again.

**Postconditions:**

1. The user is no longer authenticated in the application.
2. Admin and Participant protected pages require a new login.

--------------------------------------------------------- Use Case 8: -----------------------------------------------------

**Name:** Password Recovery and Password Change

**Brief Description:** A user can request a password-reset email from the Login page. A signed-in user can also change her password, and a newly approved Participant must replace her temporary password.

**Actors:** Admin, Participant / Survivor

**Preconditions:**

* For recovery, the user enters the email address connected to her account.
* For an in-account password change, the user is signed in.

**Basic Flow: Password Recovery**

1. The user enters her email address on the Login page.
2. The user selects Forgot Password.
3. Firebase sends a password-reset email.
4. The system displays a message asking the user to check her inbox.
5. The user follows the secure email link and chooses a new password.

**Alternative Flow: Change Password While Signed In**

1. The user opens the Password section in Profile Settings.
2. The user enters the required password information and a valid new password.
3. The system updates the authentication password.
4. The system displays confirmation.

**Alternative Flow: Replace Temporary Password**

1. A newly approved Participant signs in with her temporary password.
2. The system requires a new password and confirmation.
3. The system updates the password and removes the first-login requirement.

**Exception Flows:**

* **Missing or Invalid Email:** The system asks for a valid email address.
* **Weak Password:** The system rejects the new password and asks for a stronger one.
* **Passwords Do Not Match:** The system does not save the change.
* **Recent Authentication Required:** The system asks the user to sign in again before changing the password.
* **Too Many Requests or Technical Failure:** The system displays an error and the password remains unchanged.

**Postconditions:**

1. A reset email is sent, or the authentication password is updated successfully.
2. The old password can no longer be used after a successful password change.

--------------------------------------------------------- Use Case 9: -----------------------------------------------------

**Name:** Edit Personal Profile

**Brief Description:** A Participant can view and update her personal details, profile image, contact preferences, and selected community preferences.

**Actors:** Participant / Survivor, Database (DB)

**Preconditions:**

* The Participant is signed in.
* A Participant profile exists in the Database.

**Basic Flow:**

1. The Participant opens Profile Settings.
2. The system loads her current profile information.
3. The Participant changes one or more personal details.
4. The system validates the entered information.
5. The Participant selects Save.
6. The system updates her profile and displays the new information.

**Alternative Flow: Update Profile Image**

1. The Participant selects a new image file.
2. The system validates and uploads the image.
3. The system saves the image address in the Participant profile.

**Alternative Flow: Update Community Preference**

1. The Participant changes an available community preference, such as birthday visibility.
2. The system saves the preference in her profile.

**Exception Flows:**

* **Missing or Invalid Details:** The system highlights invalid required fields and does not save the form.
* **Invalid Image:** The system rejects a file that is not an image.
* **Image Too Large:** The system rejects an image larger than the allowed limit.
* **Database or Upload Failure:** The system displays an error and does not confirm the update.

**Postconditions:**

1. Valid profile changes are stored under the Participant's user record.
2. The updated details appear in the Participant area and relevant community views.

--------------------------------------------------------- Use Case 10: -----------------------------------------------------

**Name:** Admin Membership Application Review

**Brief Description:** The Admin reviews submitted membership applications and either approves or rejects them. Approval creates a Participant account; rejection stores the decision without creating an account.

**Actors:** Admin, Participant / Survivor, Database (DB)

**Preconditions:**

* The Admin is signed in with management privileges.
* At least one membership application exists.

**Basic Flow: Approve Application**

1. The Admin opens Users and selects Membership Applications.
2. The system displays applications and their current statuses.
3. The Admin searches, filters, or selects an application.
4. The system displays the applicant's details.
5. The Admin selects Approve and confirms the action.
6. The system creates a Participant account and profile with a temporary password.
7. The system changes the application status to Approved and records who made the decision.
8. The system records the action in the Audit Log.
9. The system sends an approval email when configured, or displays the credentials to the Admin.

**Alternative Flow: Reject Application**

1. The Admin selects Reject.
2. The Admin may enter an internal rejection reason.
3. The system changes the status to Rejected and stores the decision information.
4. The system records the action in the Audit Log.
5. The system may send a rejection email when that email template is configured.

**Exception Flows:**

* **Missing Email:** The system cannot approve the application and explains why.
* **Email Already Has an Account:** The system does not create a duplicate account.
* **Invalid Email:** The system does not approve the application.
* **Email Service Failure:** The approval or rejection remains saved; the Admin receives a fallback message.
* **Database or Authentication Failure:** The system displays an error and does not confirm an incomplete decision.

**Postconditions:**

1. The application status is Approved or Rejected.
2. An approved application has a linked Participant account.
3. The decision is available in the application list and Audit Log.

--------------------------------------------------------- Use Case 11: -----------------------------------------------------

**Name:** Donation Inquiry and External Payment

**Brief Description:** A Volunteer / Donor can view the organization's bank details and submit a donation contact inquiry. The interface also contains a credit-card donation action intended to open an External Payment System. The contact form is implemented, but the production card-payment link and payment result integration are future scope.

**Actors:** Volunteer / Donor, Database (DB), External Payment System

**Preconditions:**

* The donor is on the public Donations page.
* The donation form and bank details are available.

**Basic Flow: Submit Donation Inquiry**

1. The donor opens the Donations page and donation modal.
2. The system displays the organization's bank details and contact form.
3. The donor enters her name, phone number, email address, and optional message.
4. The system validates the required information.
5. The donor submits the form.
6. The system stores the request as a new Donation submission.
7. The system displays a confirmation message.

**Alternative Flow: Direct Bank Donation**

1. The donor reads the displayed bank details.
2. The donor completes the transfer outside the She-Na system.
3. No financial information or transfer result is stored by She-Na.

**Alternative Flow: Credit-Card Payment (Future Scope)**

1. The donor selects Donate by Credit Card.
2. The system redirects the donor to a secure External Payment System.
3. The donor enters payment information only in the external system.
4. The External Payment System processes the payment and displays success or failure.
5. A future integration may return a payment result to She-Na without exposing card details.

**Exception Flows:**

* **Missing or Invalid Contact Details:** The system displays validation messages and does not submit the inquiry.
* **Database Failure:** The system displays an error and does not confirm the inquiry.
* **External Payment Failure (Future Scope):** The External Payment System displays a failure and no successful donation is confirmed.
* **External Payment Link Unavailable:** The donor can use the displayed bank details or contact form instead.

**Postconditions:**

1. An implemented donation inquiry is stored in the Database with New status.
2. A direct bank or future card payment is handled outside She-Na.
3. She-Na does not store credit-card information.

--------------------------------------------------------- Use Case 12: -----------------------------------------------------

**Name:** Donor Inquiry Record Management

**Brief Description:** The Admin reviews and manages donation contact inquiries submitted through the public website. This workflow manages contact records, not financial transaction records.

**Actors:** Admin, Database (DB)

**Preconditions:**

* The Admin is signed in.
* At least one public donation inquiry exists.

**Basic Flow:**

1. The Admin opens the Forms page.
2. The system displays volunteer and donation submissions.
3. The Admin filters the records by Donation, status, or search text.
4. The Admin selects a donation inquiry and views its contact details and message.
5. After handling the inquiry outside the system, the Admin selects Mark as Handled.
6. The system stores the Handled status, time, and Admin identity.
7. The system records the action in the Audit Log.

**Alternative Flow: Reopen Inquiry**

1. The Admin selects a handled inquiry.
2. The Admin selects Reopen.
3. The system changes the status back to New and records the action.

**Alternative Flow: Delete Inquiry**

1. The Admin selects Delete and confirms the action.
2. The system permanently removes the contact submission.
3. The system records the deletion in the Audit Log.

**Exception Flows:**

* **No Matching Records:** The system displays an empty result for the selected filters.
* **Database Failure:** The system displays an error and does not confirm the status change or deletion.

**Postconditions:**

1. The inquiry remains New, becomes Handled, is reopened, or is deleted.
2. Completed management actions are recorded in the Audit Log.

--------------------------------------------------------- Use Case 13: -----------------------------------------------------

**Name:** Appointment Provider and Availability Selection

**Brief Description:** A Participant chooses an appointment service, provider, provider room, available date, and available time. The system prevents booking unavailable or full slots and adds a confirmed booking to the Participant's calendar.

**Actors:** Participant / Survivor, Database (DB)

**Preconditions:**

* The Participant is signed in.
* A published appointment service has providers and future appointment slots.
* Registration is open.

**Basic Flow:**

1. The Participant opens the Appointments tab on the Events page.
2. The system displays the available appointment services.
3. The Participant opens the booking flow for one service.
4. The system displays the providers, their specialties, and their assigned rooms.
5. The Participant selects a provider.
6. The system displays only dates that contain slots for that provider.
7. The Participant selects a date and an available time.
8. The Participant confirms the booking.
9. The system checks the slot capacity and duplicate-booking state.
10. The system saves the confirmed appointment and updates the slot count.
11. The appointment appears in Registered Events and the personal calendar.

**Alternative Flow: View or Cancel Existing Appointment**

1. The Participant opens an appointment that is already booked.
2. The system displays the date, time, therapist, provider room, and status.
3. If cancellation is allowed, the Participant selects Cancel Booking.
4. The system cancels the booking, releases the slot, and updates the calendar.

**Alternative Flow: Change Appointment**

1. The Participant cancels the existing appointment when cancellation is allowed.
2. The Participant opens the appointment service again.
3. She selects another provider, date, or time and confirms a new booking.
4. The system saves the replacement as a new confirmed booking.

**Exception Flows:**

* **No Dates for Provider:** The system explains that no dates are available for the selected provider.
* **Unavailable Provider at Selected Time:** The time is disabled and cannot be selected.
* **Slot is Full:** The system prevents the booking and displays an appropriate message.
* **Duplicate Booking:** The system does not create another active booking for the same Participant and slot.
* **Cancellation Closed:** The system displays the appointment details but prevents cancellation.
* **Database Failure:** The system displays an error and does not confirm the booking change.

**Postconditions:**

1. A confirmed appointment contains the selected provider, date, time, and room.
2. A cancellation updates the booking status and releases the capacity counter.
3. The personal calendar reflects the latest confirmed or cancelled booking.

--------------------------------------------------------- Use Case 14: -----------------------------------------------------

**Name:** Participant Notifications

**Brief Description:** A Participant receives Admin announcements and automatic community activity notifications in one notification panel. She can view unread counts, open notifications, and mark one or all items as read.

**Actors:** Admin, Participant / Survivor, Database (DB)

**Preconditions:**

* The Participant is signed in.
* At least one active announcement or community activity notification exists.

**Basic Flow:**

1. The Participant opens the notification bell.
2. The system loads active announcements and the Participant's recent community notifications.
3. The system displays separate General and Community groups and shows unread counts.
4. The Participant selects a notification.
5. The system marks that notification as read.
6. If it refers to a community post, the system opens and highlights that post.

**Alternative Flow: Mark All as Read**

1. The Participant selects Mark All as Read.
2. The system updates the Participant's read timestamps.
3. The unread count becomes zero for the loaded items.

**Alternative Flow: Admin Announcement**

1. The Admin creates an update with a category, title, message, and optional target Participants.
2. The system stores the active update.
3. The update appears in the selected Participants' General notifications.
4. The Admin may archive or delete the update later.

**Alternative Flow: Community Activity Notification**

1. Another Participant likes, supports, comments on, or follows the Participant's community activity.
2. The system creates an activity notification for the affected Participant.

**Exception Flows:**

* **No Notifications:** The system displays an empty notification state.
* **Archived Announcement:** The system does not show an inactive announcement to Participants.
* **Deleted or Reversed Community Activity:** The system may remove a stale notification when the notification panel is opened.
* **Database Failure:** The system displays no new data or keeps the current read state until the action can be completed.

**Postconditions:**

1. The notification remains unread, is marked read, or all loaded notifications are marked read.
2. Notification read information is stored for the Participant.

--------------------------------------------------------- Use Case 15: -----------------------------------------------------

**Name:** Community Participation and Moderation

**Brief Description:** A Participant uses the protected community to create and interact with posts. Participants can report inappropriate posts, and the Admin can moderate reported content and maintain community guidelines.

**Actors:** Participant / Survivor, Admin, Database (DB)

**Preconditions:**

* The Participant is signed in and has completed the required community profile information.
* The Participant accepts the current community guidelines when required.

**Basic Flow: Create Community Post**

1. The Participant opens the Community page.
2. The system displays the community feed and available feed filters.
3. The Participant enters post content and may choose anonymous posting when allowed.
4. The Participant submits the post.
5. The system validates and stores the post.
6. The post appears in the community feed.

**Alternative Flow: Interact With Posts**

1. The Participant selects Like, Support, Comment, or Follow.
2. The system saves the interaction and updates the visible counts.
3. When relevant, the system creates a notification for the post author.

**Alternative Flow: Manage Own Content**

1. The post author selects Edit or Delete on her own post.
2. The system saves the edited content or marks the post as deleted.

**Alternative Flow: Report Content**

1. A Participant selects Report on a post and chooses a reason.
2. The system stores the report and marks the post for Admin review when applicable.

**Alternative Flow: Admin Moderation**

1. The Admin opens Community Moderation.
2. The Admin reviews reported or active posts.
3. The Admin hides, restores, permanently deletes, or dismisses reports for a post.
4. The system records the moderation action in the Audit Log.
5. The Admin may update the community guidelines; a new version requires Participants to accept them again.

**Exception Flows:**

* **Community Setup Incomplete:** The system asks the Participant to complete the required profile information.
* **Empty or Invalid Post:** The system does not publish the content and displays validation feedback.
* **Unauthorized Edit or Delete:** The system prevents a Participant from changing another person's post.
* **Duplicate Report:** The system prevents the same Participant from repeatedly reporting the same post.
* **Database or Upload Failure:** The system displays an error and does not confirm the action.

**Postconditions:**

1. The post or interaction is stored and reflected in the community feed.
2. Reports are available for Admin review.
3. Moderated content has the selected active, hidden, restored, or deleted state.

--------------------------------------------------------- Use Case 16: -----------------------------------------------------

**Name:** Personal Notes and Reminders

**Brief Description:** A Participant can create private notes on her dashboard or calendar. A dashboard note may include a date and time and may be synchronized to the personal calendar.

**Actors:** Participant / Survivor, Database (DB)

**Preconditions:**

* The Participant is signed in.

**Basic Flow: Create Dashboard Note**

1. The Participant enters a note title in the dashboard Notes area.
2. The Participant may open the schedule controls and choose a date and time.
3. The Participant may enable calendar synchronization.
4. The Participant selects Add.
5. The system validates and saves the private note under her user account.
6. If synchronization is enabled, the system also creates a linked calendar note.

**Alternative Flow: Create Calendar Note**

1. The Participant opens the Calendar page and selects Add Note.
2. The Participant enters a title, content, date, and time.
3. The system saves the note and displays it on the selected day.

**Alternative Flow: Delete Note**

1. The Participant selects Delete on a note.
2. The system removes the private note.
3. If the dashboard note has a linked calendar note, the system removes the linked calendar entry as well.

**Exception Flows:**

* **Missing Title:** The system does not save the note.
* **Incomplete Schedule:** The system asks for both a valid date and time before calendar synchronization.
* **Invalid Date or Time:** The system displays an error and does not create the calendar note.
* **Calendar Synchronization Failure:** The dashboard note remains saved, but the system records or displays that calendar synchronization failed.
* **Database Failure:** The system displays an error and does not confirm the note action.

**Postconditions:**

1. The note is stored privately under the Participant's account, or it is deleted.
2. A synchronized note appears in or is removed from the personal calendar.

--------------------------------------------------------- Use Case 17: -----------------------------------------------------

**Name:** Admin Audit Logging and Review

**Brief Description:** The system records important Admin changes so that authorized Admins can review who performed an action, what was changed, and when it happened. Current logging covers event changes, membership decisions, user role changes, form-submission management, booking or registration actions, community moderation, and public-content changes.

**Actors:** Admin, Database (DB)

**Preconditions:**

* The Admin is signed in.
* The Admin performs an action connected to the audit service.

**Basic Flow: Record Admin Change**

1. The Admin creates, updates, deletes, approves, rejects, hides, restores, or otherwise manages supported system data.
2. The main action is saved in the Database.
3. The system creates an Audit Log entry.
4. The entry stores the Admin identity, action type, target, summary, details, and timestamp.
5. The entry receives an expiration date based on the current retention period.

**Alternative Flow: Review Audit Log**

1. The Admin opens Admin Changes.
2. The system displays recent Audit Log entries in newest-first order.
3. The Admin searches by Admin name or email, filters by activity type or date, or clears the filters.
4. The Admin opens an entry to view its summary and details.

**Exception Flows:**

* **No Matching Entries:** The system displays an empty state for the selected filters.
* **Audit Read Failure:** The system displays an error and does not show incomplete results as confirmed data.
* **Audit Write Failure:** The system reports or records the failure. Depending on the original action, that action may already have been saved and must not be repeated without checking its result.
* **Expired Entry:** An entry older than the configured retention period may be removed automatically.

**Postconditions:**

1. A supported Admin action has a corresponding immutable Audit Log record when logging succeeds.
2. Authorized Admins can review and filter the stored records.

## User Use cases:

**Participant / Survivor:**

* Submit a Participant membership application
* Register and activate an account
* Log in and log out
* Recover or change a password
* Edit personal profile information
* Register for or cancel a workshop
* Select a provider and book, cancel, or replace an appointment
* View registered activities in the personal calendar
* Read and manage notifications
* Create and interact with community posts
* Report community content
* Create and delete private notes and reminders

**Volunteer / Donor:**

* Submit a volunteer contact or interest form
* View donation information
* Submit a donation contact inquiry
* Use an external card-payment service when the future production integration is completed

**Admin:**

* Log in and log out
* Create, update, and delete events
* Review, approve, and reject membership applications
* Manage Participant roles and account status
* Manage workshop registrations and appointment bookings
* Review and manage volunteer and donation inquiries
* Publish, archive, and delete Participant announcements
* Moderate community content and guidelines
* Review Admin Audit Log entries
