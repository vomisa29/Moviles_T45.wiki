| Functional Scenarios List | Name   | Persona | Scenario   | Interaction                                                                                                                                                                                               |
| --- | ---------- | ------- | ------------------------------------- | ----------------------- |
| 1                         | Attending to a match of the sport | Andrés, 28-year-old casual football player | Given that Andrés confirmed his participation in a football match through the app, I want to receive reminders and directions to the field, so that I can arrive on time and smoothly check in to play.                           | Andrés gets a push notification 1 hour before the game, uses integrated maps to navigate to the field, and checks in with a tap upon arrival so the organizer sees he is present.                        |
| 2                         | Starting to use the app, creating an account | Sofia, 23-year-old university student | Given that Sofia downloaded the app for the first time, I want to create an account quickly with my email or social login and set my sport preferences, so that I can start discovering matches relevant to me right away.         | Sofia signs up with Google login, selects preferred sports (football, volleyball), sets her skill level, and enables location sharing so the app shows her upcoming nearby matches.                      |
| 3                         | Finding and Joining a Match     | Laura, 26-year-old amateur soccer player | Given that Laura just finished work and has free time in the evening, I want to open the app, filter soccer matches nearby at my skill level, and join one that starts within the next two hours, so that I can play in balanced teams. | Laura uses search filters (location, time, sport, skill level), selects a match, confirms participation, and receives an instant notification of team assignment.                                         |
| 4                         | Creating and Managing a Match   | Carlos, 32-year-old tennis enthusiast | Given that Carlos has a tennis court booked for Saturday morning, I want to create a match in the app, invite friends, and open it to other nearby players if they don’t confirm, so that I can ensure the match happens as planned. | Carlos fills out match details (sport, court, date/time, max players), sends invitations, and uses the confirmation tracker. If spots remain, the system suggests local players with matching skill levels. |

| 5 | | | | |
| 6 | | | | |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |

| Quality Scenarios List | Name   | Quality attributes | App status and context    | Changes in the context     | System reaction                                                                                 |
| ---- | ----------------- | ----------------- | ---------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------- |
| 1                      | Reliable Match Confirmation | Reliability / Availability | A user has joined a match, and the system is waiting for enough confirmations to lock the event. | One or more players cancel last minute or fail to confirm.       | The app automatically notifies substitutes, rebalances teams, or reschedules to avoid cancellations. |
| 2                      | Quick Match Discovery    | Performance / Usability | A user opens the app to look for a match filtered by location, sport type, and skill level. | The user applies multiple filters and expects results instantly. | The system queries the backend efficiently and returns results within 2 seconds.                  |

| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |




| Mini-Sprints | Page |
| -------- | ------- |
| MS1 | [[S1MS1]]  |
| MS2 | [[S1MS2]]    |
| MS3 | [[S1MS3]]    |
| MS4 | [[S1MS4]]    |