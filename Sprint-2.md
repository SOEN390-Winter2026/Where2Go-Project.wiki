# **INTRODUCTION**
Sprint 2 consists of implementing the features of the first core requirement, which is [Explore the campus map](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/1). Some documentation has been refactored and edited in order to properly align with our work and the project theme. All of it will be explained in this section below.

# Mockups for next Sprint
##  Manual building selection on the campus plan 
<img width="657" height="639" alt="Frame 7" src="https://github.com/user-attachments/assets/648eb720-5726-4fe2-8498-af1f16596023" />

## Viewing standard transport and Suttle bus
<img width="657" height="639" alt="Frame 8" src="https://github.com/user-attachments/assets/be34632b-6b48-428b-9d86-cb56a09b2093" />

## Displaying chosen route on map 
<img width="657" height="639" alt="Frame 9" src="https://github.com/user-attachments/assets/848bde40-6cb0-47fb-9747-29344c6844a2" />

### Sprint 2 Summary 

The sprint 2 focused on implementing the core functionalities of our navigation application. These features improved the usability of the application and enhanced the overall user experience. To start off, we updated the UI mockups for epic 1, as per the product owner suggestions and feedback, and designed the initial interfaces of our app. 

The implemented features include Landing page ( connected through user google account and a skip button), a Questionnaire Page to identify the user status (Student, Teacher or Visitor) and the Loading page to improve user experience during data fetching. More complex features such as viewing the Google map, detecting live location and distinguishing the campus vs city building and finally a toggle button were also implemented throughout this sprint.

A major functional enhancement in this sprint was the implementation of distinguishing campus building from city buildings. This feature ensures to visually identify Concordia campuses (both SGW and Loyola) locations on the map. We implemented it by highlighting the buildings in boxes and additionally putting pins on each building. These pins, once you click on them, displays additional information on the building such as name and link to redirect the user to the concordia website. 

Challenges: 
Testing and test coverage were particularly time-consuming and required significant effort to ensure reliability.
UI consistency across different pages required extra coordination between team members.
Some implementation challenges were encountered while integrating map rendering with building highlighting, which required additional debugging and refinement.

### US-1.1 View different campus maps (SGW and Loyola)
As a user, I want to switch between SGW and Loyola campus maps, so that I can view the correct campus layout.

What’s been done:
- Set a pin located at both campus locations 
- Created a toggle in the side bar menu allowing fast recentering to either campus

*insert screenshots*

Framework and libraries
https://github.com/react-native-maps/react-native-maps/blob/master/docs/marker.md

Product owner addition:
The pin is only used by us to set the location, make it invisible to the user

### US-1.2 Distinguish SGW and Loyola campus buildings from city buildings
As a user, I want to visually distinguish Concordia buildings from city buildings, so that I can easily identify campus locations.

What’s been done:
- Visual map highlight for buildings of concordia campus in burgundy red
- Popup with information on building

![image0](https://github.com/user-attachments/assets/27850101-2715-46a5-86d8-392c16a9a917)

Framework and libraries
https://github.com/react-native-maps/react-native-maps/blob/master/docs/polygon.md

### US-1.3 Enable current location on map
As a user, I want to see my live location on the campus map, so that I know where I am relative to nearby buildings.

What’s been done:
- The side bar menu has a location icon
- The location icon, after clicking, will prompt the user for location access permission (if not previously agreed), and once permission is given, the map will have a blue marker at the user’s location.

Framework and libraries
https://github.com/react-native-maps/react-native-maps/blob/master/docs/polygon.md

Product owner addition:
- If user's current location is in a building, the building's highlight changes color

### US-1.4 Detailed building information
As a user, I want to access detailed information about a building, so that I can obtain relevant details about it.

What’s been done:
- Clickable pins with popups over every building, the pop up provides information overview (only works on IOS) 
- Pop up link allows user to go to the official Concordia site for more information on the building

*insert screenshots of android emulator & ios

Framework and libraries
https://github.com/GoktuqCan/react-native-maps-touchables

Fixes to do:
- Make the pop up work in Android

### Testing
Jest : https://docs.expo.dev/develop/unit-testing/
- frontend - where2go folder contains test
- In vscode terminal, run
- `cd frontend/where2go `
- `npm install supertest --save-dev`
- `npm test`
- The terminal should tell you if the tests passed or not
Current unit test coverage includes:

Maestro
- workflows - maestro contains test
- In GIT BASH terminal, cd to Where2Go project
- `curl -fsSL "https://get.maestro.mobile.dev/" | bash`
- Follow the instructions on the terminal to install maestro. Make sure 
- `maestro`
- Can run/is a valid command. Sometimes you need to make a new terminal
- Start the app on emulator
- `cd workflows/maestro`
- `maestro test example.yml`
example.yml is as named, an example of how to write the maestro files for end to end testing.
Current end to end test coverage includes:

## ARCHITECTURE

### General Description

After discussing the need for an architectural change, the team concluded that a **Microservices Architecture** is better suited for our project. Microservices consist of a collection of small, independent services that together form a large-scale application. Each service is responsible for a specific functionality and can be developed, deployed, and maintained independently.
By separating the application into independent services, changes or failures in one service do not directly impact others. This architecture promotes scalability, maintainability, and fault isolation. The primary goal of microservices is to clearly define and enforce the single responsibility of each service while enabling faster and safer development cycles.

### Implementation

In accordance with the **Single Responsibility Principle (SRP)**, each service must have one clear purpose. This principle applies not only to services but also to files, classes, and functions. Each file should focus on a single responsibility, making the system easier to understand, test, and maintain.

This approach has already been applied in our project. For example, the left sidebar responsible for displaying map-related features is separated from the menu bar used for navigation between campuses and buildings. By organizing these features into distinct files and components, team members can work on their assigned tasks without disrupting others, resulting in faster development and fewer merge conflicts.

The main changes in the application upon implementation of the architecture is the isolation of the Google Maps API and Google Calendar API in different files.  

This principle should be consistently applied across both the backend and frontend.

On the backend, files should be organized based on purpose. For instance, the map.js file is responsible for retrieving campus and building coordinates used to display markers on the map. In future sprints, a separate file such as googleCalendar.js will be introduced to handle calendar data and event retrieval. This separation ensures that each backend service remains focused and easy to extend.
Similarly, the frontend should follow the same organizational structure. Since frontend components are often tightly integrated, careful separation is essential to avoid confusion and unintended side effects. Currently, the project already follows this practice by separating test files from source code and grouping functionalities into appropriate folders. This structure improves readability and makes the codebase easier to navigate.

From a coding perspective, code within each file should also be well-organized and readable. Related logic should be written in consecutive blocks rather than scattered throughout the file. Proper commenting further clarifies the purpose of each section of code, making debugging and future modifications easier.

Adopting a Microservices Architecture will significantly support our development throughout all sprints. It enables CI/CD integration, promotes agile development, and reduces the risk of failures spreading across features. By isolating responsibilities at both the service and code level, the team can build a more scalable, maintainable, and resilient application.


### Sprint Retrospective

[Wiki page Sprint 2 Retro Jan 26 - Feb 8]()
