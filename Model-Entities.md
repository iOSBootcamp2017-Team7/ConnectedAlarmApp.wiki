# Models/Entities for Connected Alarm App
### User
* id
* userName
* firstName
* lastName
* email
* mobile
* profileImage
* profileMessage

### Participant
* id
* user
* score
* status

### Alarm
* id
* adminUser
* participants - list of participant
* status
* fromDate
* toDate
* score
* groupAlarm - a boolean - groupAlarm?

### AlarmTime
* id
* alarmTime [datetime]
* date

### Alarm Contest
* id
* alarmTime [Entity]
* alarm
* status
* creationTime
