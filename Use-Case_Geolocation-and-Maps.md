|Use Case Name|Habit Following|
|------|------|
|ID|06.01.01|
|Importance Level|Low|
|Primary Actor|User|
|Use Case Type|Essential|
|Stakeholders and Interests|User – wants to optionally attach the current location to habit event|
|Brief Description|This use case describes how user has the option to add the current location to one habit|
|Trigger|User click attach location button|
|Preconditions|the user should be logged in, and Have the current location, have a current activity open.|
|Postconditions|other participants could see where the user is.|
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
|Postconditions|the result shows the filtered list.|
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
#### SubFlow:
|User|System|
|------|------|
|**More option on maps view**||
|Select habit||
||Present habit|
___
|Use Case Name|Show History Map|
|------|------|
|ID|06.03.01|
|Importance Level|Low|
|Primary Actor|User|
|Use Case Type|Essential|
|Stakeholders and Interests|User – wants to see a map view of recent habit events from participants following|
|Brief Description|This use case describes how user sees recent habits of the following users|
|Trigger|User click show on map button on the following page |
|Preconditions|Have the habit list of the following participant.|
|Postconditions|the user adds the same habit as the other users.|
|Relationships:|Association:	|
||Include:|
||Extend: The map view extends the habit list of the following participant |
||Generalization:|
#### Normal Flow of Events:
|User|System|
|------|------|
|View of habits of following users||
|Initiate “following map”||
||Get location|
|Submit How recent (default 2 days)||
||List friends on the map|
#### SubFlow:
|User|System|
|------|------|
|**More option on maps view**||
|Change days||
||Update the recent days value|
||Display new datas on the map|
___
|Use Case Name|Show History Map|
|-----|-----|
|ID|06.04.01|
|Importance Level|Low|
|Primary Actor|User|
|Use Case Type|Essential|
|Stakeholders and Interests|User – highlight habit events of user/other participants with 5km of current location|
|Brief Description|This use case describes how user see highlight of habit events on map with 5km|
|Trigger|User click High light button|
|Preconditions|Have the location, and the list of habit events either for user or other participants|
|Postconditions|the user goes offline which could not see anything|
|Relationships|Association:	|
||Include:|
||Extend: the map extends the habit list|
||Generalization:|
#### Normal Flow of Events:
|User|System|
|------|------|
|Initiate “highlight” ||
||Get location|
|Select who to display, how recent (default 3 hours)||
||Present friends in 5 km radian|
#### SubFlow:
|User|System|
|------|------|
|**More option on maps view 1**||
|Zoom in and out||
||Repeat with different range|
|**More option on maps view 2**||
|Change the time||
||Update with events happened in a different time span|