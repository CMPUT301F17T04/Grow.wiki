|Use Case Name| Profile|
|-----------|------------|
|ID| 07.01.01|
|Importance Level| Middle|
|Primary Actor| Participants|
|Use Case Type| External|
|Stakeholders and Interests| Participant - who wants to be use the app without internet connection|
|Brief Description:| This use case describes how a participant will add, edit or delete while their device is offline and able to synchronize their changes when set to online.|
|Trigger| Participant wants use the app while offline.|
|Preconditions|User’s phone is offline and user want to add, delete or edit the habits.|
|Postconditions| User’s input changes will be synchronized after the phone is online.|
|Relationships|Association: One Participant|
||Include: Habits History, Habit Events|
||Extend: Habit Events|
||Generalization:Habit Events, Habit History|
#### Normal Flow of Events:
|User|Machine System|
|------|------|
|Goes offline on the phone||
||Open the app while offline|
|Add a habit while offline||
||Delete a habit while offline|
|View the added or deleted habits||
||Closes the app|
|Goes online on the phone||
||Opens the app again|
|Sees added and deleted habits||
||View the added or deleted habits|
______________________________________________________________________________________