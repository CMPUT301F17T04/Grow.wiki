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
____
|Use Case Name|Show History Map|
|-----|-----|
|ID|06.02.01|
|Importance Level|Low|
|Primary Actor|User|
|Use Case Type|Essential|
|Stakeholders and Interests|User – wants to see a map view of filtered events|
|Brief Description|This use case describes how user see the habit events on the map with filtered result|
|Trigger|User click show on map button|
|Preconditions|Have the list of habits, with filter applied.|
|Postconditions||
|Relationships:|Association:	|
||Include:|
||Extend: The map view extends the habit list |
||Generalization:|
#### Normal Flow of Events:
|User|System|
|------|------|
|View of a list filtered list||
|Select “Show on map”||
||Request coordinate|
||Display on map|
|Select one location||
||Display habit event in a same location|
___