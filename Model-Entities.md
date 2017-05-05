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
* alarm _[pb: alarm id to identify the alarm this user is participating in]_
* score
* status _[pb: status would be: invited, accepted, rejected]_

### Alarm
* id
* adminUser
* ~~participants - list of participant~~ _[pb: alarm id added to participant table]_
* status
* alarmTime [Entity] _[pb: added alarmTime to this table as AlarmContest table seemed redundant]_
* fromDate
* toDate
* ~~score~~ _[pb: unnecessary as score exist in participant table]_
* groupAlarm - a boolean - groupAlarm?
* creationTime

### AlarmTime
* id
* alarmTime [datetime]
* ~~date~~ _[pb: not sure why we needed date or if this was for creation date/time?]_
* days - list of week days _[pb: added to maintain the list of weekdays when alarm should be active]_

### ~~Alarm Contest~~ _[pb: redundant. didn't seem to solve much purpose. Moved alarmTime to alarm table]_
* ~~id~~
* ~~alarmTime [Entity]~~
* ~~alarm~~
* ~~status~~
* ~~creationTime~~

### Days _[pb: static table for days of week]_
* id
* dayOfWeek