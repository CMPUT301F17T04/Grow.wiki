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
|Postconditions|Both participants are successfully followed each other| 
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
______________________________________________________________________________________
|Use Case Name|Habit Sharing|
|-----------|------------|
|ID|05.02.01|
|Importance Level|Middle|
|Primary Actor|Participant|
|Use Case Type|Detail, Essential|
|Stakeholders and Interests|Sender participant -  wants to grant another participant permission to follow its habit details.|
||Target participant - wants to receive the message and permission from the sender.|
|Brief Description|This use case describes how one participant grant another participant permission to follow the statuses of all my habits, and follow for each of my habits, its most recent event.|
|Trigger|One participant grant another|
|Type|External|
|Preconditions|Both participants are registered|
|Postconditions|Both participants are successfully followed each other| 
|Relationships|Association:  Two participants|
||Include:|
||Extend:|
||Generalization:|
#### Normal Flow of Events:
|User|System|
|------|------|
|Click “Share Habits”||
||Change permission status for the target (True)|
||Send share message|
||Change view of the sender participant|
||Receive message|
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
______________________________________________________________________________________
|Use Case Name|Permission List View|
|-----------|------------|
|ID|05.03.01|
|Importance Level|High|
|Primary Actor|Participant|
|Use Case Type|Detail, Essential|
|Stakeholders and Interests||
|Brief Description|This use case displays a the habit statuses' list of the participants user is granted to follow, ordered by participant identifier then habit title.|
|Trigger|Click to view|
|Type|External|
|Preconditions|All participants are registered|
|Postconditions|All participants can see the displayed list| 
|Relationships|Association:|
||Include:|
||Extend:|
||Generalization:|
#### Normal Flow of Events:
|User|System|
|------|------|
|Click “Sharing List”||
||Create list view of all granted participants|
#### SubFlows(More options on target view):
|User|System|
|------|------|
|For each participant in the list, long click on it||
||Jump to detail view for particular participant|
#### Alternate/Exceptional Flows: