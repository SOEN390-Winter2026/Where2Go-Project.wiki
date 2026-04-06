# Unit Testing

We use Jest to conduct unit testing for the Expo/React Native frontend of our campus navigation app. The unit tests are located in the frontend/where2go folder and can be executed in the VS Code terminal. To run the tests, navigate to the frontend directory, install the required dev dependency, and run the test command:

Jest : https://docs.expo.dev/develop/unit-testing/

* cd frontend/where2go
* npm install supertest --save-dev
* npm test

The terminal will display whether the tests passed or failed. 
For our campus navigation app, the relevant units to test are small, independent parts of the application that contain core logic and UI components. 
These includes:

* Building data validation - making sure that each building has a name, address, code, latitude and longitude
* Error Modals - testing error handling component, to make sure that error modals appear when something goes wrong   
* Live location handling -  testing permission and location logic using unit tests with mocking. This is implemented using Jest and React Native Testing Library, where the expo-location module is mocked so that no real GPS or device permissions are required.
etc.

Features that depended on real GPS, device permissions or Google Maps rendering cannot be fully tested with unit tests. They are instead tested using end-to-end testing using Maestro.

### Unit Test Results 

Procedure to generate Unit Test results:
1. Install this dependency: `npm install --save-dev jest-html-reporter`
2. Modify package.json: 
`{
  "jest": {
    "reporters": [
      "default",
      ["jest-html-reporter", {
        "pageTitle": "Test Report",
        "outputPath": "./test-report.html"
      }]
    ]
  }
}`
3. run: `npm test`
4. test-report.html will be generated in the same directory

[Sprint 3]
<p align="center">
  <img src="https://github.com/user-attachments/assets/fc8dabcb-0685-4c12-90c8-b5fe2d8ce127" width="900" alt="Unit test" />
</p>

To access the complete report, click the file below:

[Where2Go Test Report.pdf](https://github.com/user-attachments/files/25403224/Where2Go.Test.Report.pdf)

[Sprint 4]

All unit tests have been implemented, including features, functions, logics, etc.

<img width="576" height="228" alt="image" src="https://github.com/user-attachments/assets/a78e8946-cb41-490d-ab03-1049510b2b18" />

To access the complete report, click the file below:

[Where2Go Test Report.pdf](https://github.com/user-attachments/files/25821956/Where2Go.Test.Report.pdf)

[Sprint 5]

<img width="569" height="235" alt="image" src="https://github.com/user-attachments/assets/8731994d-a4e4-4932-8fca-56aa7447f83c" />

To access the complete report, click the file below:

[Where2Go Test Report.pdf] (https://github.com/user-attachments/files/26162962/Test.Report.pdf)

[Sprint 6]

<img width="1811" height="521" alt="image" src="https://github.com/user-attachments/assets/36da0376-a922-4320-88a6-91e771c225ab" />

To access the complete report, click the file below:

[Report.pdf](https://github.com/user-attachments/files/26486239/Report.pdf)

# Test Code Coverage

### Test Code Coverage Results 

[Sprint 3]
<p align="center">
  <img src="https://github.com/user-attachments/assets/e35bbe1d-8be7-4bf7-95df-ed4dd9761ada" width="900" alt="Code Coverage"/>
</p>

This coverage report indicates the percentage of tests that are implemented to cover all features and functions. These tests have covered all parts of each page, which most of them are at 100%. The ones that are not, some tags are not fully functional and its feature is not yet implemented.

[Sprint 4]

<img width="1898" height="455" alt="image" src="https://github.com/user-attachments/assets/2e755601-59cd-4978-8936-0422f9bf4b35" />
<img width="1896" height="561" alt="image" src="https://github.com/user-attachments/assets/cd1caf19-0137-4050-9b83-4fa5be468702" />
<img width="1895" height="42" alt="image" src="https://github.com/user-attachments/assets/62fe6c3e-0fe2-4ee6-a8e0-d6f1517d0242" />
<img width="1897" height="41" alt="image" src="https://github.com/user-attachments/assets/4b03a95b-d2d7-40e1-ba49-bd58888e461c" />
<img width="1894" height="189" alt="image" src="https://github.com/user-attachments/assets/e3703562-49df-4c0a-a2b6-530267546948" />
<img width="1896" height="191" alt="image" src="https://github.com/user-attachments/assets/22a14987-4ef3-4a65-9338-c1154d650fa3" />

As Strategy and Facade design patterns have been implemented, unit tests have been organized by features, which makes it easier to navigate through the files. The team also had to do a lot of unit tests as the files for the strategies contain more methods and functions. These unit tests covered all required testings for all implementations, which is why the percentage is close to a 100%.

[Sprint 5]

<img width="1900" height="494" alt="image" src="https://github.com/user-attachments/assets/0b9efa12-c319-4291-89b8-8e391fedd660" />
<img width="1901" height="597" alt="image" src="https://github.com/user-attachments/assets/82d4c1c3-4905-4047-be7a-4f2e35ff29ad" />

The overall coverage result is very high. The tests for the Indoor Map has not yet been completed as the team has divided the tasks and put some of them for sprint 6.

[Sprint 6]

<img width="1900" height="492" alt="image" src="https://github.com/user-attachments/assets/d9d15736-8e19-4a25-8bf0-1c74e05d623b" />

Through the sprints, the test coverage has always been maintained highly, which ensures that regressions are caught early and the codebase remains resilient to change. When you maintain that level of discipline over multiple sprints, you're essentially buying "insurance" for your future self. It ensures that:

- Logic remains sound: Even as you add complex features like map clustering or calendar integrations, the core "where2go" engine stays predictable.

- Deployment stress is minimized: You can push updates to the App Store or Play Store with the confidence that a minor change in a helper function didn't accidentally break the login flow.

- Technical debt is kept in check: It forces the team to write testable, modular code rather than "hacky" shortcuts that are impossible to verify.

# Acceptance Testing
## Release 1
### Sprint 2
U.S.1.1: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/60 <br>
U.S.1.2: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/61 <br>
U.S.1.3: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/62 <br>
U.S.1.4: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/63 <br>

## Release 2

### Sprint 3
U.S.2.1: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/152 <br>
U.S.2.2: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/153 <br>
U.S.2.3: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/154 <br>
U.S.2.4: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/155 <br>
U.S.2.5: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/156 <br>
U.S.6.1: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/157 <br>
U.S.6.2: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/158 <br>

### Sprint 4

U.S.3.1: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/204 <br>
U.S.3.2: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/205 <br>
U.S.3.3: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/206 <br>
U.S.3.4: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/207 <br>
U.S.3.5: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/208 <br>
U.S.3.6: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/284 <br>

### Sprint 5

### Sprint 6:

U.S.5.1: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/243 <br>
U.S.5.2: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/244 <br>
U.S.5.3: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/245 <br>
U.S.5.4: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/246 <br>
U.S.5.5: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/247 <br>
U.S.5.6: https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/248 <br>

# System/End-2-End Tests

We use Maestro to conduct end-to-end (E2E) testing for the Expo/React Native frontend of our campus navigation app. Maestro simulates real user interactions (taps, swipes, navigation) on an emulator or simulator. The E2E test flows are stored in the .github/workflows/maestro directory and can be executed from the terminal.

Maestro docs: https://maestro.mobile.dev/

To run the tests locally:

* Run this command in git bash : curl -fsSL "https://get.maestro.mobile.dev/" | bash
* Run the app on emulator
* Navigate to .workflows/maestro
* Run this command : maestro test [file name].yml

When the test is executed, Maestro performs the actions defined in the YAML flow file (such as tapping UI elements and swiping panels) and reports whether the flow passed or failed in the terminal. These tests are mainly used for features that cannot be reliably validated with unit tests, such as those that depend on real device behavior, navigation, and user interaction timing.

For our campus navigation app, the main features tested with Maestro include:

Navigation flows – verifying that users can move between screens correctly (e.g., opening and closing panels).

UI interactions – testing gestures such as swiping the POI panel and pressing control buttons.

Integration behavior – ensuring that UI components, map views, and panels work together as expected.

Features that depend on real GPS signals, device permissions, or Google Maps rendering are difficult to fully test with unit tests. These are instead validated through Maestro E2E tests, where real user-like behavior is simulated on an emulator or simulator.



### User Story 1.1: View different campus maps and User Story 1.2: Distinguish campus buildings from city buildings
![distinguish-capus-buildings-and-campuses-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/f58f1ee6-3faa-47e1-affb-17bf24e6ea1f)

### User Story 1.3 : Enable current location on the map

![ScreenRecording2026-03-08232417-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/f7f67656-d05d-4c69-8d76-a293a2f6a640)

### User Story 1.4: View detailed building information
![view-building-info-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/e0e897d3-377a-4016-a371-8222c8ded300)

### User Story 2.1: Manual building selection on the campus plan
![manual-building-selection-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/fba6d622-32bd-4b25-958b-55035e550553)

### User Story 2.2: Using current location as starting point
![set-current-location-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/e8cdc8c3-e6ad-4bc0-aba0-4668b3e32217)

### User Story 2.3 : Viewing standard transport and Shuttle bus
![ScreenRecording2026-02-27155335-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/61ac2101-803b-497f-b4b6-fad88b240d8c)

### User Story 2.4 : Display chosen route on map overlay
![ScreenRecording2026-03-08212035-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/c94a0e35-0be8-4d9c-88e8-3a0e16e556f8)

### User Story 2.5 : Handling unavailable routes
![ScreenRecording2026-02-27155447-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/eeaa04e1-72bc-44ad-bbea-66e6ba4444b8)


### User Story 3.1 : Generate Directions to my next class
![3 1maestro](https://github.com/user-attachments/assets/03833dae-369f-41c9-906a-562d150fa548)

### User Story 3.2 : View upcoming events from multiple calendars
![maestro3 2](https://github.com/user-attachments/assets/e6a104fb-ef82-4b0f-89c8-0a780dabe963)

### User Story 3.3 : Identify the location of my upcoming event
![maestro3 3](https://github.com/user-attachments/assets/980ff04c-00c7-45e0-b2d2-973e0f9c8d3d)

### User Story 3.4 : Save the calendars from Google Calendar
![3 4maestro](https://github.com/user-attachments/assets/e72e614f-d3f3-43fc-9764-71535c7d91ad)

### User Story 5.1 : Locate rooms from both campuses (Loyola and SGW)
![poi5-1-ezgif com-crop](https://github.com/user-attachments/assets/ab4f1807-add1-41a2-9901-3e69a7881cc0)


### User Story 5.4: Highlight indoor POIs
![indoorpoi-ezgif com-crop](https://github.com/user-attachments/assets/7ff869ad-7ad2-4450-bfbd-a4aacc965d20)

### User Story 6.1: Search POI by distance range
![poipanel-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/afc697f2-2336-4dad-9fe8-8f6efdf7c1e4)

### User Story 6.2: View POI details & get directions to selected POI
![poidirections-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/bf2edf8d-5374-4a72-b2ae-e21b875172c4)

# Usability Testing

## Sprint 3

### 6.5.1 Metrics
To evaluate the usability of our campus navigation app, we will use the following metrics:

####  **Completion rate**
Completion rate measures the percentage of users who successfully complete a task.
The rate can be calculated by using the following formula:
> Completion rate = (Number of successful users / Total number of users) x 100

We want the completion rate to be as high as possible

Example:
"How many users successfully found a building?"

#### **Number of errors**
These errors are different from bugs or technical errors. This metric refers to the number of errors a user makes while performing the given tasks. 
These errors we can be categorize into two types: 
1. Slips - small errors that happen by accident, such as typing the wrong letter or pressing the wrong button.
2. Mistakes - when users misunderstand how the app works, because the design is confusing
The number of errors can be calculated by counting all mistakes a user makes while completing a task. A lower number of errors indicates better usability.

Example:
"Choosing a route and"



####  **Duration metric**
Measures how long it takes a user to complete a task. A shorter task time indicates a more efficient design. Duration metric can be calculated by using the following formula:
> Task time = End time - Start time

####  **Satisfaction metric**
This metric measures how satisfied users are with their overall experience while using the product. It is usually collected using short survey. A commonly used method is the System Usability Scale (SUS), where users answer 10 simple questions and rate them from 1 to 5 point scale. 

### 6.5.2 Tools/Methodology
The team will conduct moderated remote usability testing sessions. Participants will be given predefined tasks to complete using the application while their interactions are observed and recorded. Testing sessions will be conducted via video conferencing tools (discord, teams, zoom, e.t.c).
The application will be distributed using Expo Go in tunnel mode, allowing participants to access the application on their personal devices without requiring app store deployment.

### 6.5.3 User Group Characteristics
Participants will primarily consist of Concordia University students, as they represent the main target audience of the Campus Guide application. The study will include 5–7 participants with a mix of technical and non-technical backgrounds to ensure diverse usability feedback.

## Sprint 4

Testing Metrics, Tasks given to users and tools used have been changed from sprint 3 to sprint 4.

### Metrics

Task completion rate:
Measures the percentage of participants who successfully completed a task.

Task failure rate:
Measures the percentage of participants who were unable to complete a task.

Time on task:
Measures how long participants took to complete each task.

Click interactions:
Used to observe where users interacted with the interface and how they navigated through the tasks.

System Usability Scale (SUS):
Participants answered a SUS questionnaire after completing the tasks to evaluate the overall usability of the application.

### Tool

Usability testing was conducted using Useberry. This platform allows task-based usability testing with session recordings, click tracking, and post-test surveys.
Participants accessed the deployed version of the Where2Go web application and completed the assigned tasks directly in their browser. The platform recorded user interactions, completion rates, and time spent on each task.
Some limitations were observed when interacting with some elements. These limitations affected some interactions, especially when selecting buildings for directions. Despite this, the platform still provided useful insights into user behavior.

### User Group Characteristics
The usability test involved five participants.
Participants were students who regularly use web applications and digital tools. Since the Where2Go app is designed to help students navigate Concordia campuses, this group represents the intended users.

### Test Results

Open analytics: Explore the app freely

Participants were asked to freely explore the app so we could observe what feels intuitive for new users. They took 1m40s on average for this. Based on the “Interactive Clicks” analytics, one key insight from this section is that without any explanation, the POI feature did not feel intuitive to users as they struggled to load them. They took 53 seconds on this feature but only clicked 16 times. The clicks were only concentrated on the “Load” button after selecting a range

Task 1: Toggle Campus Switch

Participants were asked to switch to the Loyola campus and open the information panel for any building.
Users were generally able to locate the campus switch and interact with the map without difficulty. Participants naturally clicked on buildings to view their information panels, suggesting that the map interaction is intuitive.

Task 2: Outdoor Directions

Participants were asked to get directions from the Hall Building to JMSB.
This task had the lowest success rate. Several users attempted the task but were unable to fully complete it. The average time spent on this task was approximately 1 minute and 47 seconds. Session recordings showed that users expected to select buildings directly on the map to generate directions automatically without opening the directions panel, but we didn’t implement it that way.

Task 3: Access Calendar

Participants were asked to open the calendar panel and connect to Google Calendar.
All five participants successfully completed this task. The average completion time was about three seconds, indicating that the feature was easy to find and use.

Task 4: Points of Interest Feature

Participants were asked to use the POI feature to find nearby points of interest.
Three out of five participants completed the task successfully, resulting in a 60 percent completion rate. The average time spent on the task was approximately 49.7 seconds. Some users explored the interface before understanding the workflow, suggesting that the feature could benefit from clearer visual guidance.

SUS Results

Participants completed the System Usability Scale questionnaire after finishing the tasks.
The final SUS score was 69 out of 100. This corresponds to a grade of B and an adjective rating of “Okay.”
result indicates that the Where2Go interface is average and still has room for improvement.

### Analysis and Actions
The usability test highlighted several strengths and areas for improvement.
Users interacted comfortably with the map interface and were able to explore buildings naturally. This indicates that the map works well as the central interface element.
The calendar feature performed very well and was easy for participants to discover. The current menu structure appears to support this feature effectively.
The directions feature caused the most difficulty. Participants attempted to generate directions but were not always able to trigger the intended interaction. Improving the reliability of this workflow should be a priority.
The points of interest feature worked for some users but required additional exploration for others. Improving visual feedback and making the filtering workflow clearer could help users understand the feature more quickly.
Future improvements will focus on clarifying the POI workflow and ensuring that the directions feature works in a way that is intuitive for the users. 


## Sprint 5 Iteration 1

Testing metrics, tasks given to users and tools used have been updated from sprint 4 to sprint 5. The goal of this usability test was to evaluate the usability of the fully integrated web version of the Where2Go application after implementing indoor navigation, calendar mock integration, and improved UI interactions.

### Metrics

Task completion rate: Measures the percentage of participants who successfully completed each task.

Task failure rate: Measures the percentage of participants who were unable to complete a task.

Time on task: Measures how long participants took to complete each task.

Click interactions: Used to observe how users navigated through the interface and which elements they interacted with.

Post-test questionnaire: Participants answered usability questions after completing the tasks to evaluate the overall usability of the application.

### Tool

Usability testing was conducted using Maze. This platform allows live website usability testing with path-based tasks, time tracking, completion rate statistics, and post-test questionnaires. Participants accessed the deployed version of the Where2Go web application directly through the Maze testing environment and completed the assigned tasks in their browser. The platform recorded completion rates, time spent on each task, and questionnaire results.

Some limitations were observed due to the fact that the application uses dynamic URL parameters to control navigation. Because Maze detects success based on URL changes, some successful interactions were not always detected as completed tasks. Despite this limitation, the test still provided useful insights into user behavior and interface clarity.

### User Group Characteristics

The usability test involved seven participants, five of whom completed the entire study. Participants were students who regularly use web applications and digital tools. Since the Where2Go application is designed to help Concordia students navigate campus buildings, this group represents the intended users of the system.

### Test Results

Task 1: Find information about a building

Participants were asked to open the information panel for a building on the map.
Four participants completed the full path successfully.
Completion time ranged from 0.18 seconds to 64.1 seconds.
Most users were able to click on buildings naturally, confirming that the map interaction remains intuitive.

Task 2: Set departure building

Participants were asked to select a building as their departure location.
Four participants successfully completed the task.
Completion time ranged from 8.65 seconds to 53.12 seconds.
Users generally understood how to use the building information modal, although some took longer to locate the correct button.

Task 3: Get directions between buildings

Participants were asked to generate directions between two buildings.
Only one participant successfully completed the full path.
Completion time ranged from 0.13 seconds to 43.27 seconds.
This task had the lowest success rate. Some users did not understand that both departure and destination must be selected before directions appear. This suggests that the workflow for directions is still not fully intuitive.

Task 4: Open indoor navigation

Participants were asked to open the indoor navigation view for a building.
Three participants successfully completed the task.
Completion time ranged from 12.78 seconds to 48.19 seconds.
Some users were unsure where to click after opening the building information panel, indicating that the indoor navigation button could be more visible.

Task 5: Check upcoming events

Participants were asked to open the calendar panel and view upcoming events.
Four participants completed the task successfully.
Completion time ranged from 1.83 seconds to 22.22 seconds.
Most users were able to find the calendar quickly through the menu, showing that the navigation structure is clear.

Task 6: Use the POI slider

Participants were asked to use the Points of Interest slider to display nearby locations.
Four participants successfully completed the task.
Completion time ranged from 4.68 seconds to 63.93 seconds.
Some users needed time to understand the workflow of selecting a range and pressing the load button, but the majority were able to complete the task.

### Questionnaire Results

Participants answered usability questions after completing the tasks.

Overall usability: average score 3.8 / 5
Navigation clarity: average score 4.8 / 5
Finding buildings and directions: average score 4.6 / 5
Indoor navigation usefulness: average score 3.4 / 5
Interface design clarity: average score 4.4 / 5

Difficulty level:
60% Neutral
40% Very easy

These results indicate that the interface is generally clear and easy to navigate, but some features such as indoor navigation and directions still require improvement.

### Analysis and Actions

The usability test confirmed that the main map interface is intuitive and easy to use. Participants were able to interact with buildings naturally and access most features without instructions. The calendar and POI features performed well and were easy to locate through the menu. The indoor navigation and directions workflows caused the most difficulty. Some users did not understand the required sequence of actions to generate directions or open indoor navigation. This suggests that additional visual guidance or clearer buttons may be needed. Another limitation observed during testing is that Maze sometimes failed to detect task completion due to dynamic URL parameters used by the web version of the application. This did not prevent users from completing the tasks but affected some completion statistics.

Future improvements will focus on making the directions workflow more intuitive and improving the visibility of indoor navigation controls.

## Sprint 5 Iteration 2

Following feedback from the initial usability testing, a second iteration was conducted with improved and more comprehensive tasks. These tasks were redesigned to better reflect real-world user scenarios by combining multiple interactions into single tasks. This allowed for a more accurate evaluation of how users interact with the application as a whole. We still used Maze as a tool and had 17 participants, 10 of which completed the whole study.

### Test Results

_**Success rate measurement**_

 The success rate was measure by determining how many reached the final path (desired path for every task). This can be shown in the screenshots of the final page heatmaps below where we see the number of participants that reached that page in the top left corner of the image.

Task 1: Explore map

Participants were asked to switch campuses and open a building information panel.
Out of 17 recorded responses, 8 participants successfully completed the task.
Completion time ranged from 0 to 163.66 seconds, with an average of approximately 38.9 seconds.
Two extreme values (above 130 seconds) were identified as outliers and excluded from adjusted analysis. After removing these outliers, the average completion time drops to approximately 24.2 seconds, which better reflects typical user performance.
This task evaluated users’ ability to navigate between campuses and interact with buildings on the map. Most users were not able to complete the task, indicating that the interaction is not intuitive. This was observable by looking at the screen metrics and screen recordings, most users didn’t even touch the toggle button to switch to loyola campus.

<img width="1920" height="1128" alt="Screenshot 2026-04-05 225122" src="https://github.com/user-attachments/assets/03a455fe-8fda-4c23-83e6-157f147440fd" />

screen recording link: https://youtu.be/kjtWVXBO9UU

Task 2: Get directions between buildings

Participants were asked to navigate from Hall building to MB building and view directions.
Out of 12 responses, 5 participants successfully completed the task, resulting in a success rate of approximately 42%.
Completion time ranged from 0 to 147.06 seconds, with an average of approximately 42 seconds.
This task required multiple steps, including selecting a destination and accessing directions. The relatively low success rate and high average completion time indicate that users experienced difficulty understanding the workflow.
The large variation in completion times further suggests that some participants were unsure how to initiate directions or required multiple attempts before succeeding. This was also supported  by the screen recordings. Most users set departure and destination buildings in the respective buildings’ information panels and then abandoned the task. They did not open the “directions” page at all. This means getting directions between buildings is not very intuitive for users and justifies refactoring.

<img width="1920" height="1128" alt="Screenshot 2026-04-05 234405" src="https://github.com/user-attachments/assets/a210fcea-c166-4871-9a28-a564c138499b" />

https://github.com/user-attachments/assets/17a2f2f4-f547-4bf3-980b-0a1e3251a9da


Task 3: POI slider

Participants were asked to use the POI feature to display nearby locations and select one.
Out of 11 responses, 8 participants successfully completed the task, resulting in a success rate of approximately 73%.
Completion time ranged from 0 to 388.93 seconds, with an average of approximately 55.6 seconds.
One extreme value (388.93 seconds) was identified as an outlier and excluded from adjusted analysis. After removing this outlier, the average completion time drops to approximately 18.6 seconds, which better reflects typical user performance.
These results indicate that while the feature is usable, its discoverability is inconsistent. Some users were able to complete the task quickly, while others struggled to locate or understand the feature.

<img width="1920" height="1128" alt="Screenshot 2026-04-05 234501" src="https://github.com/user-attachments/assets/ef6f69a3-aac3-46bc-b1c5-a4e9e0094ba1" />

https://github.com/user-attachments/assets/61503ae9-6283-47f7-98f2-9bde8ee5be46


Task 4: Find your next class location

Participants were asked to open the calendar and view their upcoming schedule.
Out of 10 responses, 8 participants successfully completed the task, resulting in a success rate of 80%.
Completion time ranged from 4.96 to 77.76 seconds, with an average of approximately 32.1 seconds.
The high success rate indicates that most users were able to locate the calendar feature. However, the variation in completion times suggests that while some users found it immediately, others required additional time to navigate through the interface.

<img width="1920" height="1128" alt="Screenshot 2026-04-05 234533" src="https://github.com/user-attachments/assets/c1fe5431-37c8-469a-937b-d3144db6d8d7" />

https://github.com/user-attachments/assets/98f0bb8e-6286-4cdb-a58c-8435d7d756d7


Task 5: Open indoor navigation

Participants were asked to open indoor navigation, select a floor, and access the directions form.
Out of 10 responses, 8 participants successfully completed the task, resulting in a 80% success rate.
Completion time ranged from 4.86 to 129.48 seconds, with an average of approximately 46.9 seconds.
Two higher values (above 100 seconds) were identified as mild outliers. After excluding these values, the adjusted average completion time is approximately 28.2 seconds.
While all users were eventually able to complete the task, the variation in completion times suggests that the workflow is not immediately intuitive and requires multiple steps to understand.

<img width="1920" height="1128" alt="Screenshot 2026-04-05 234559" src="https://github.com/user-attachments/assets/56363ad8-a3b3-43d1-9ac7-3aaca5ecbe2b" />

https://github.com/user-attachments/assets/f2618b43-32b6-40b7-bf5a-505393bf67c1



### Questionnaire Results

Participants answered usability questions after completing the tasks.
Overall usability: 4.2 / 5
Navigation clarity: 3.7 / 5
Finding buildings and directions: 3.9 / 5
Indoor navigation usefulness: 3.3 / 5
Interface design clarity: 4.2 / 5
Difficulty level:

* 60% Easy

* 10% Very easy

* 10% Neutral

* 20% Difficult


These results indicate that while the application is generally easy to use and visually clear, more complex workflows such as directions and indoor navigation still present challenges.

### Refactoring Decisions

Based on these results, the following features will be refactored:

* Directions workflow (task 2): Simplify the process of setting a destination and generating directions, as users struggled with this task and required significant time to complete it.


* POI feature discoverability (task 3): Improve visibility and clarity of the POI feature, as users were not immediately able to locate or understand it.


* Indoor navigation flow (task 5): Reduce complexity and improve guidance within indoor navigation, as users required additional time to complete the multi-step process.


These refactoring decisions are justified by the combination of low success rates, high completion times, and observed user hesitation (screen recordings), which consistently point to difficulties in multi-step workflows.

Pull request: https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/282


## Test Results Screenshots and Documentation

### Sprint 4 (Useberry and Maze)

https://app.useberry.com/sharing-results/K7tgfgRAOoIPdY/?segmentID=30022375-da37-46d1-a394-a7ec64bf5498

### Sprint 5 (Maze)

task 1 (find information about a building):
 
![maze_screenshot_interaction](https://github.com/user-attachments/assets/47a74699-3574-46d3-a054-949393cdd68f)

![maze_screenshot_interaction](https://github.com/user-attachments/assets/35e249cc-9ec9-4da2-8eba-cf8a252830f5)

[sprint-5-soen-390_block-results_website.csv](https://github.com/user-attachments/files/26174272/sprint-5-soen-390_block-results_website.csv)

task 2 (set your departure building):
 
![maze_screenshot_interaction (1)](https://github.com/user-attachments/assets/426a5d44-861c-43c6-96a2-01c1d50ba2ba)

[sprint-5-soen-390_block-results_website (1).csv](https://github.com/user-attachments/files/26174287/sprint-5-soen-390_block-results_website.1.csv)

task 3 (get directions between buildings): 

![maze_screenshot_interaction (2)](https://github.com/user-attachments/assets/39d5cb02-4f0a-4b8d-a09d-0f40a3d71c31)

[sprint-5-soen-390_block-results_website (2).csv](https://github.com/user-attachments/files/26174291/sprint-5-soen-390_block-results_website.2.csv)

task 4 (open indoor navigation):
 
![maze_screenshot_interaction (3)](https://github.com/user-attachments/assets/fdb40a09-2a77-4482-9545-5d67592252a2)

[sprint-5-soen-390_block-results_website (3).csv](https://github.com/user-attachments/files/26174295/sprint-5-soen-390_block-results_website.3.csv)

task 5 (check your upcoming events):

![maze_screenshot_interaction (4)](https://github.com/user-attachments/assets/09533f80-00c5-49ff-bf3e-1e9313ca1046)

![maze_screenshot_interaction (5)](https://github.com/user-attachments/assets/703595fd-07a1-4fd4-af82-eb28375bb4f2)

[sprint-5-soen-390_block-results_website (4).csv](https://github.com/user-attachments/files/26174309/sprint-5-soen-390_block-results_website.4.csv)
 
task 6 (POI slider):

![maze_screenshot_interaction (6)](https://github.com/user-attachments/assets/4ae120ff-0a95-4ea6-887a-82c7315e17db)

[sprint-5-soen-390_block-results_website (5).csv](https://github.com/user-attachments/files/26174312/sprint-5-soen-390_block-results_website.5.csv)

