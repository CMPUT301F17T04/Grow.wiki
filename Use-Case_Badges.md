|Use Case Name|Golden Badge|
|------|------|
|ID|07.01.01|
|Importance Level|Low|
|Primary Actor|User|
|Use Case Type|Detail|
|Stakeholders and Interests|User – wants to get a golden badge when finished the habit before timer|
|Brief Description|This use case describes how user will earn a golden badge in the app|
|Trigger|User create a new habit|
|Preconditions|the user should have created a habit, and have the timer on.|
|Postconditions|user will earn a golden badge.|
|Relationships:|Association:	|
||Include:|
||Extend: Badges extend User and HabitEvent|
||Generalization:|
#### Normal Flow of Events:
|User|System|
|------|------|
|Create a new habit||
||Set the timer|
|Finish the habit||
||Update the finished habit |
|Earn the golden badge||
____

|Use Case Name|Silver Badge|
|------|------|
|ID|07.02.01|
|Importance Level|Low|
|Primary Actor|User|
|Use Case Type|Detail|
|Stakeholders and Interests|User – wants to get a silver badge when finished the habit after timer|
|Brief Description|This use case describes how user will earn a silver badge in the app|
|Trigger|User create a new habit|
|Preconditions|the user should have created a habit, and have the timer on.|
|Postconditions|user will earn a silver badge.|
|Relationships:|Association:	|
||Include:|
||Extend: Badges extend User and HabitEvent|
||Generalization:|
#### Normal Flow of Events:
|User|System|
|------|------|
|Create a new habit||
||Set the timer|
|Timer runs out ||
||Finish the habit|
|Update the finished habit ||
||Get the silver badge|
____

|Use Case Name|Bronze Badge|
|------|------|
|ID|07.03.01|
|Importance Level|Low|
|Primary Actor|User|
|Use Case Type|Detail|
|Stakeholders and Interests|User – wants to get a bronze badge when finished the habit the next day|
|Brief Description|This use case describes how user will earn a bronze badge in the app|
|Trigger|User create a new habit|
|Preconditions|the user should have created a habit |
|Postconditions|user will earn a bronze badge|
|Relationships:|Association:	|
||Include:|
||Extend: Badges extend User and HabitEvent|
||Generalization:|
#### Normal Flow of Events:
|User|System|
|------|------|
|Create a new habit||
||Set the timer|
|Run out of the timer||
||Finish the habit next day |
|Update the finished habit during the new day||
||Earn the bronze badge|
____

|Use Case Name|Participation Badge|
|------|------|
|ID|07.04.01|
|Importance Level|Low|
|Primary Actor|User|
|Use Case Type|Detail|
|Stakeholders and Interests|User – wants to get a participation badge when added a photo to their habits|
|Brief Description|This use case describes how user will earn a participation badge in the app|
|Trigger|User create a new habit|
|Preconditions|the user should have created a habit|
|Postconditions|user will earn a golden badge.|
|Relationships:|Association:	|
||Include:|
||Extend: Badges extend User, Models, HabitEvent|
||Generalization:|
#### Normal Flow of Events:
|User|System|
|------|------|
|Create a new habit||
||Select upload a photo|
|Take a photo of your current habit||
||Upload the photo to the habit |
|Earn the participation badge||
____

|Use Case Name|DailyEarnedBadges|
|------|------|
|ID|07.05.01|
|Importance Level|Low|
|Primary Actor|User|
|Use Case Type|Detail|
|Stakeholders and Interests|User – wants to see the badges they earn that day|
|Brief Description|This use case describes how user will see the badges they earned that day|
|Trigger|User wants to see their daily badges|
|Preconditions|the user should have earned at least one badge that day|
|Postconditions|user will see the badges they earned that day|
|Relationships:|Association:	|
||Include: GoldenBadge, SilverBadge, BrozenBadge, ParticipationBadge|
||Extend: User, HabitEvent|
||Generalization:|
#### Normal Flow of Events:
|User|System|
|------|------|
|Create a new habit||
||Set the timer|
|Finish the habit any time to earn any badge||
||Update the finished habit |
|Go to user's profile||
||See the badges earned that day|
____