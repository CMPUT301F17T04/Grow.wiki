|Use Case Name|Habit Following|
|------|------|
|ID|06.01.01|
|Importance Level|Low|
|Primary Actor|User|
|Use Case Type|Essential|
|Stakeholders and Interests|User – wants to optionally attach the current location to habit event|
|Brief Description|This use case describes how user have the option to add the current location to one habit|
|Trigger|User click attach location button|
|Preconditions|Have the current location, have a current activity open.|
|Postconditions||
|Relationships:|Association:	|
||Include:|
||Extend: Geo location extends habit detail|
||Generalization:|
#### Normal Flow of Events:
|User|System|
|------|------|
|View of habit detail||
|Click add location button ||
||Request location|
|Confirm location||
||Add location|
|Save change||
||Present updated event|