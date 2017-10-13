|Use Case Name|View Habit History|
|-----------|------------|
|ID|04.01.01|
|Importance Level|Middle|
|Primary Actor|Participant|
|Stakeholders and Interests|
|Brief Description| This use case describes how a participant view his habit history as a list, sorted in reverse chronological order(most recent coming first).|
|Trigger|Click to view history|
|Type|External|
|Preconditions|User has a history|
|Postconditions|the participant wants to add his favourate habit| 
|Relationships|Association:|
||Include:|
||Extend:|
||Generalization:|
#### Normal Flow of Events:
|User|System|
|------|------|
|Click “View my habit history”||
||Create list view of all habit history|
______________________________________________________________________________________
|Use Case Name|Filter History by Type|
|-----------|------------|
|ID|04.02.01|
|Importance Level|Middle|
|Primary Actor|Participant|
|Stakeholders and Interests|
|Brief Description|This use case describes how a participant filter his habit history list to show only a particular type of habit.|
|Trigger|Click to filter type|
|Type|External|
|Preconditions|User has history type|
|Postconditions||view of history|
|Relationships|Association:|
||Include:|
||Extend:|
||Generalization:|
#### Normal Flow of Events:
|User|System|
|------|------|
|Click “Habit Type”||
||Create list view of all types of habit.|
#### SubFlows(More options on target view):
|User|System|
|------|------|
|Click one type inside list view||
||Display habit in history of this type|
________________________________________________________________________________
|Use Case Name| Filter History by Given Word|
|-----------|------------|
|ID|04.03.01|
|Importance Level|Middle|
|Primary Actor|Participant|
|Use Case Type|Detail, Essential|
|Stakeholders and Interests||
|Brief Description|This use case describes how a participant filter his habit history list to show only habit events whose comment text contains a given word.|
|Trigger|Click to view|
|Type|External|
|Preconditions|Participant is registered|
|Postconditions|Participant finds the one he wanted| 
|Relationships|Association:|
||Include:|
||Extend:|
||Generalization:|
#### Normal Flow of Events:
|User|System|
|------|------|
|Click view “View my habit events”||
||Create a editable text to get user input word |
#### SubFlows(More options on target view):
|User|System|
|------|------|
|Type a word||
||Display habit events with its comment contains this word.|