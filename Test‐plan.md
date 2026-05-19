## Test Cases

| Test ID | Test description                          | Pre-Condition               | Test Steps                                                                                                             | Test Data                 | Expected Results                                         | Actual Results | Pass / Fail |
|---------|-------------------------------------------|-----------------------------|------------------------------------------------------------------------------------------------------------------------|---------------------------|---------------------------------------------------------|----------------|-------------|
<html>
<body>
<!--StartFragment-->
Test ID | Test description | Pre-Condition | Test Steps | Test Data | Expected Results | Actual Results | Pass / Fail
-- | -- | -- | -- | -- | -- | -- | --
TC-006 | Register participant for an available event | Participant user is already signed in; Firebase is connected; Firestore has at least one document in events with status: published and available capacity. | User view:1. Open /events in the app.2. Locate an available event, for example Yoga Workshop.3. Click Register Now.4. Check that the event card changes to Registered.Behind the scenes:5. Open Firebase Firestore.6. Check events/{eventId}/registrations/{uid}.7. Check users/{uid}/registrations/{eventId}.8. Refresh /events and confirm the count uses the registration subcollection count. | Existing Firestore event in events/{eventId}:title: Yoga Workshop, status: published, maxParticipants: 20, valid startTime, location.Before test: events/{eventId}/registrations has 8 docs.Signed-in participant: UID <uid>, email participant@test.com, display name Test Participant. | User view: Register Now changes to a loading state, then the event shows Registered. The visible count changes from 8 / 20 to 9 / 20.Behind the scenes: Firestore creates events/{eventId}/registrations/{uid} with userId, userName, userEmail, status: confirmed, checkedIn: false, registeredAt, participantName, and participantEmail. Firestore also creates users/{uid}/registrations/{eventId} with eventId, eventTitle, eventDate, eventLocation, status: confirmed, checkedIn: false, and registeredAt. | TBD | TBD

<!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment-->
Test ID | Test description | Pre-Condition | Test Steps | Test Data | Expected Results | Actual Results | Pass / Fail
-- | -- | -- | -- | -- | -- | -- | --
TC-006 | Register participant for an available event | Participant user is already signed in; Firebase is connected; Firestore has at least one document in events with status: published and available capacity. | User view:1. Open /events in the app.2. Locate an available event, for example Yoga Workshop.3. Click Register Now.4. Check that the event card changes to Registered.Behind the scenes:5. Open Firebase Firestore.6. Check events/{eventId}/registrations/{uid}.7. Check users/{uid}/registrations/{eventId}.8. Refresh /events and confirm the count uses the registration subcollection count. | Existing Firestore event in events/{eventId}:title: Yoga Workshop, status: published, maxParticipants: 20, valid startTime, location.Before test: events/{eventId}/registrations has 8 docs.Signed-in participant: UID <uid>, email participant@test.com, display name Test Participant. | User view: Register Now changes to a loading state, then the event shows Registered. The visible count changes from 8 / 20 to 9 / 20.Behind the scenes: Firestore creates events/{eventId}/registrations/{uid} with userId, userName, userEmail, status: confirmed, checkedIn: false, registeredAt, participantName, and participantEmail. Firestore also creates users/{uid}/registrations/{eventId} with eventId, eventTitle, eventDate, eventLocation, status: confirmed, checkedIn: false, and registeredAt. | TBD | TBD

<!--EndFragment-->
</body>
</html>