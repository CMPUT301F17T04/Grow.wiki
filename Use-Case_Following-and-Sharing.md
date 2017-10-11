# US 07.01.01
|Use Case Name|Habit Following|
|-----------|------------|
|ID|05.01.01|
|Importance Level|Middle|
|Primary Actor|Participant|
|Use Case Type|Detail, Essential|
|Stakeholders and Interests|Sender participant - wants to ask another participant to follow its habit details.|
||Target participant - wants to receive the information from the sender.|
|Brief Description|This use case describes how one participant ask another to follow the statuses of all their habits, and follow for each of their habits, its most recent event.|
|Trigger|One participant send request|
|Type|External|
|Preconditions|Both participants are registered|
|Postconditions|| 
|Relationships|Association:  Two participants|
||Include:|
||Extend:|
||Generalization:|
#### Normal Flow of Events:
|User|System|
|------|------|
|View of the target participant||
|Click “Send Following Request”||
||Recieve Request|
|Confirm request (Y/N)||
||Change permission status (True/False)|
||Send back result|
||Change view of the target participant|
|Receive result||
#### SubFlows(More options on target view):
|User|System|
|------|------|
|Click “Habits status”||
||Display all habits|
|Click “Most recent event”||
||Display most recent event with details|
#### Alternate/Exceptional Flows:
|User|System|
|------|------|
|For each habit, click “Follow”||
||Change display of follow status (successfully)|