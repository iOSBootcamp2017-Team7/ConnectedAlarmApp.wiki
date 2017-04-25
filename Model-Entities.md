# Models/Entities for Connected Alarm App
### User
* userName
* firstName
* lastName
* email
* mobile
* profileImage
* profileMessage

### Participant
* user
* score
* status

### Alarm
* adminUser
* participants - list of participant
* alarmTime 
* status
* fromDate
* toDate
* score
* groupAlarm - a boolean - groupAlarm?
