|Use Case Name|Golden Badge|
|------|------|
|ID|07.01.01|
|Importance Level|Low|
|Primary Actor|User|
|Use Case Type|Detail|
|Stakeholders and Interests|User – wants to get a golden badge when finished the habit before timer|
|Brief Description|This use case describes how user will earn a golden badge in the app|
|Trigger|User create a new habit|
|Preconditions|the user should have created a habit, and Have the timer on.|
|Postconditions|user will earn a golden badge.|
|Relationships:|Association:	|
||Include:|
||Extend: Badges extend User and HabitEvent|
||Generalization:|
#### Normal Flow of Events:
|User|System|
|------|------|
|Create a new habit||
|Set the timer||
||Finish the habit|
|Update the finished habit ||
||Earn the golden badge|
____