Features:
**Must do**
- Habits (Main functionalities due Nov.4):
  - Add
  - Delete
  - Edit
  - View (all)
  - View (to-do today)
  - View statistical habits status
- Habit Event (Main functionalities due Nov.4):
  - Add
  - Delete
  - Edit
  - Comment
  - View (all)
  - Add photograph
  - Geographical location
- Profile (Due Nov.4):
  - Unique identifiable
- Following & sharing (Main functionalities due Nov.4):
  - Allow or deny following
  - Ask for following
  - Geolocation Map
  - Able to see my recent habit events
  - See the map of the recent habit events for participants following 
  - Only see events happened within 5km of my current location
- Offline Behavior (Main functionalities due Nov.4):
  - add , edit, or delete a habit even while offline
  - Synchronize once get online

### Half-Way Testing start Nov.8
- Finish Use Case US01.01.01 - US01.07.01, US02.01.01 - US02.06.01, US04.01.01

### Fully Testing start Nov.18
- US 01.08.01 - As a participant, I want for each habit type, a visual and statistical habit status indicator to show how closely I am following its plan.
- US 02.07.01 - As a system administrator, I want the storage for each photographic image to be under 65536 bytes.
- US 03.01.01 - As a participant, I want to be uniquely identifiable.
- US 04.02.01 - As a participant, I want to filter my habit history list to show only a particular type of habit.
- US 04.03.01 - As a participant, I want to filter my habit history list to show only habit events whose comment text contains a given word.
- US 05.01.01 - As a participant, I want to ask another participant to follow the statuses of all their habits, and follow for each of their habits, its most recent event.
- US 05.02.01 - As a participant, I want to grant another participant permission to follow the statuses of all my habits, and follow for each of my habits, its most recent event.
- US 05.03.01 - As a participant, I want to view as a list the habit statuses of the participants I am granted to follow, ordered by participant identifier then habit title.
- US 06.01.01 - As a participant, I want to optionally attach my current location to a habit event.
- US 06.02.01 - As a participant, I want to see a map of the habit events (that have locations) from my filtered habit history list.
- US 06.03.01 - As a participant, I want to see a map of the recent habit events (that have locations) from participants I am following.
- US 06.04.01 - As a participant, I want to highlight habit events of mine or by participants I am following that are within 5 km of my current location.
- US 07.01.01 - As a participant, I want to add, edit, or delete a habit event while offline, and have any of these changes synchronized once I get connectivity.

**Backlog:**
- Habit event:
  - If user completes 90% of the goal, we ask user if he/she want to keep going or finish anyway. Then we will tell the user that we treat this as “finished”.
  - When creating habit events, we ask user to enter the amount of time for each habit task goal.
- Build a badge mechanics to encourage user to keep his/her plan on track
  - Eg. FInished 10 tasks without missing any task will lead to a badge
  - Eg. Missing no habit event within 1/2/6/12 months

**Reuse Statement**
- There is no implementation of any third party libraries so far but Gson.
