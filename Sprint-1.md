# **INTRODUCTION**
Concordia is a multi-campus university and operates with two different campuses, Loyola and Sir Georges William. Both of these campuses are geographically different and have different building structures. Oftentimes, navigation across these campuses is very challenging and time consuming. New staff members, students, visitors as well as individuals with accessibility needs face difficulties switching between building, locating classrooms and finding transportation services to move from one campus to another. 

The “Where2Go” is a mobile application that serves as a campus guide and a navigation app. It is developed using React Native as a frontend framework and a combination Node.js and Express for the backend development. This app aims to provide an integral solution for both indoor and outdoor navigation across Concordia Campuses. It helps the students, staff, visitors and newly admitted members to navigate around Loyola and Sir Georges William Campus. The integration between outdoor map and indoor floor plan allows the user to transition between streets, buildings and classrooms, while offering a seamless navigation experience across Concordia campuses. 

### Purpose  
This project aims to solve a real problem. There's no single navigation tool that smoothly connects outdoor and indoor campus navigation while also integrating class schedules and transportation like the Concordia Shuttle.

1. Switch between Loyola and SGW campuses: Users face challenges while toggling and switching between geographically separated Loyola and SGW campuses.
2. Building Identification and distinction from city buildings: Once users are on google maps, the distinction between city structures and university building becomes quite difficult, which often leads to confusion and waste of time. 
3. Academic calendar integration: Oftentimes, students stress when trying to locate their next class based on their current location and face late arrival due to lack of an automatic schedule notification.
4. Indoor Navigation Guide: The outdoor GPS gives direction for any outdoor navigation however indoor navigation is the most challenging requirement of this project. 
5. Transportation Services: Students who have classes in different campuses often face challenges finding the proper mode of transport in order to get to their classes on time. Integrating Shuttle services will allow the students to make the optimal choice of transportation. 

###  Target Audience: 
1. Former and Newly Admitted Students: This app will allow the students to locate between classes according to their academic schedule and navigate between buildings and campuses. 
2. Staff Members and Teachers: This app will allow these members to locate their lecture hall, specific office and meeting rooms and different departments. 
3. Visitors: This app will allow these members to explore the campus building and their offices/facilities they wish to visit. 
4. Individuals with disabilities:  This app will provide specialized indoor routing and help these individuals move easily across the campus, making it more accessible and inclusive. 

# **REQUIREMENTS**
* Feature Choice 
These are the reasons accompanied by the research regarding why we have chosen the usage of Google Calendar over the usage of Concordia’s Open Data API.
1. Higher accuracy: Since most students maintain their own Google Calendar, it's more likely to be more accurate and reduces the risk or outdated/incorrect data
2. Easier transition/more reliable : Lots of students already use Google calendar, so this will make for an easier setup
3. Less dependency on Concordia Open Data API: We are unfamiliar with the institutional data and its quality which could affect UX
4. Better Documentation for Google Calendar API

# **BACKLOG** 
## **EPIC 1 - Feature #1: Explore the campus map**
As a Concordia student, I want to view both SGW and Loyola campus maps, so that I can distinguish and navigate between the campus buildings using my live location.
[Epic on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/1)

**User Stories**:
### 1. **User Story 1.1: View different campus maps (Loyola and SGW)**
As a user, I want to switch between SGW and Loyola campus maps, so that I can view the correct campus layout.

**Acceptance test:**
- Given I am viewing the map interface
- When I toggle between SGW and Loyola using the campus switch button
- Then the system should display only the selected campus map

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/8)

### 2. **User Story 1.2: Distinguish SGW and Loyola campus building from local/city buildings**
As a user, I want to visually distinguish Concordia buildings from city buildings, so that I can easily identify campus locations.

**Acceptance test:**
- Given the map displays both Concordia and city buildings
- When I view or select a Concordia building (color coded by highlighted edges and labels on the buildings)
- Then the system will allow you to view the name and department of that building found alongside the city building

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/9)

### 3. **User Story 1.3: Enable current location on the map**
As a user, I want to see my live location on the campus map, so that I know where I am relative to nearby buildings.

**Acceptance test:**
- Given location permissions are enabled
- When I activate live location
- Then the system should display my current location and nearby buildings on the map

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/10)

### 4. **User Story 1.4: View detailed building information**
As a user, I want to access detailed information about a building, so that I can obtain relevant details about it.

**Acceptance test:**
- Given campus buildings are displayed on the map
- When I select a building
- Then the system should redirect me to the building information page

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/11)

## **EPIC 2 - Feature #2: Outdoor Directions**
As a Concordia student, I want to get outdoor directions between Concordia buildings, so that I can navigate between campuses using my preferred transportation method.
[Epic on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/2)

**User Stories**:	
### 1. **User Story 2.1: Manual building selection on the campus plan**
As a User, I want to select my starting location and destination by typing a name or tapping a building, so that the system can calculate valid routes between them.
		
**Acceptance test:**
- Given I am viewing the map interface
- When I select “Starting Location” and “Destination”, and type in the name of the      building or tap the building on the map
- Then the system should use these coordinates to find all the possible routes

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/6)

### 2. **User Story 2.2: Using current location as starting point**
As a User, I want to use my device’s live location as the starting point for navigation, so that I don’t have to manually type in where I am as a starting location.

**Acceptance test:**
- Given I am currently on campus with location service enabled
- When I choose to use my current location as a starting point and set my destination
- Then the system should use the coordinates of my current location as a starting point for the routes

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/12)

### 3. **User Story 2.3: Viewing standard transport and Shuttle bus**
As a User, I want to see travel options including Concordia’s shuttle bus and all the other options Google Maps offers, so that I can choose the fastest and most convenient way to go to my destination.
	
**Acceptance test:**
- Given I selected a start and destination building
- When I request direction to my destination
- Then the system should display the real-time possible ways to get to my destination using Google Directions service and Concordia Shuttle

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/13)

### 4. **User Story 2.4: Displaying chosen route on map**
As a User, I want the system to highlight my selected route on the map overlay, so that I can visually follow the way to my destination.

**Acceptance Test:**
- Given the possible routes are displayed
- When a user selects one route
- Then the system should update the map overlay and show the chosen route to the destination

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/14)

### 5. **User Story 2.5: Handling unavailable routes**
As a User, I want the system to notify me when a route cannot be calculated, so that I am not left confused by a blank route list when navigation is impossible.
		
**Acceptance Test:**
- Given I have selected a start and destination building
- When there are no available or valid routes generated
- Then the system should display a clear error message

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/15)

## **EPIC 3 - Feature #3: Generate Directions to my next class**
As a Concordia student, I want to access my Google Calendar and retrieve information for my courses, so that the application can generate directions to my next class.
[Epic on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/3)

**User Stories**:
### 1. **User Story 3.1: Generate Directions to my next class**
As a user, I want to link my Google Calendar to the app, so that the system can access my events.

**Acceptance Test:**
- Given I am a user of the navigation app
- When I choose to link my Google Calendar account
- Then the system should connect to google calendar and retrieve the events

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/16)

### 2. **User Story 3.2: View upcoming events from multiple calendars**
As a user, I want to be able to access multiple calendars so that I can access all the events on each calendar.

**Acceptance Test:**
- Given my Google calendar is linked
- When I access “upcoming events” feature
- Then the system should display all relevant events from the selected calendar

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/17)

### 3. **User Story 3.3: Identify the location of my upcoming event**
As a user, I want to have my next event’s location in Concordia registered in the system so that I know where to go.

**Acceptance Test:**
- Given my Google Calendar is linked and an upcoming class exists
- When the system retrieves the next scheduled event
- Then the system should extract and identify the event’s location if it is within Concordia campuses

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/18)

### 4. **User Story 3.4: Save the calendars from Google Calendar**
As a user, I want to save my calendars so that I don’t have to link again for my next session.

**Acceptance Test:**
- Given my Google Calendar is linked and multiple calendars exist
- When the system retrieves the desired calendars 
- Then the user has an option to save the calendars in order to facilitate the navigation

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/19)

### 5. **User Story 3.5: Generate the directions to my next event**
As a user, I want to get the directions to the location of my next event so that I can reach it without getting lost.

**Acceptance Test:**
- Given I have an upcoming event within Concordia Campuses
- When I select “Generate directions”
- Then the system will generate a mix of outdoors and indoors navigation guidelines to my destination

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/20)

## **EPIC 5 - Feature # 5: Indoor Directions**
As a User, I want to be able to get directions between buildings on the same campus, so that I can navigate between rooms of the same building or rooms between different buildings.
[Epic on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/4)

**User Stories**:
### 1. **User Story 5.1: Locate rooms from both campuses (Loyola and SGW)**
As a User, I want to find a specific room from either Concordia campus so that I can select those locations as departure or destination points.

**Acceptance Test:**
- Given the navigation app supports both Loyola and SGW indoor campus maps
- When I either (1) use the search bar or (2) press on a specific classroom at indicated floor
- Then the system will display an option to select the room as a start or destination point

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/21)

### 2. **User Story 5.2: Generate the shortest path directions**
As a User, I want to view the quickest access to my destination point so that I can get to it in the shortest amount of time possible.

**Acceptance Test:**
- Given I have selected a start point and destination point
- When I select “Generate directions”
- Then the system will generate indoors, and outdoors if necessary, navigation guidelines to my destination

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/22)

### 3. **User Story 5.3: Display specialized directions for students with disabilities**
As an Individual with a disability, I want to view the most accessible path to my destination point so that I can get the necessary support or accommodation for my journey.

**Acceptance Test:**
- Given I am a student that requires additional support or accommodations to get to my destination
- When I activate a toggle
- Then all future directions will be generated with the necessary support or accommodations in mind

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/23)

### 4. **User Story 5.4: Highlight indoor points of interest**
As a user, I want to see highlighted indoor points of interest, such as washrooms, water fountains, stairs and elevators, so that I can easily locate facilities while navigating.

**Acceptance Test:**
- Given I am viewing the indoor map of a building
- When the map is displayed
- Then the system will highlight facilities such as washrooms, water fountains, stairs and elevators within the building

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/24)

### 5. **User Story 5.5: Display directions between rooms in different floors**
As a user, I want to view directions between rooms in different floors, so that I can easily navigate multi-floor buildings.

**Acceptance Test:**
- Given I have selected a starting room and a destination room on another floor
- When I select “Generate directions”
- Then the system will generate indoor navigation instructions, including stairs or elevators, to reach the desired destination

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/25)

### 6. **User Story 5.6: Display indoor directions between buildings on the same campus**
As a user , I want to view indoor directions from one building to another within the same campus so that I can easily navigate from one building to another.

**Acceptance Test:**
- Given I have selected a starting building and a destination building within the same campus
- When I select “Generate Directions”
- Then the system will display indoor directions, and will include outdoor directions only if necessary, to reach the desired destination

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/26)

## **EPIC 6 - Feature #6: Outdoor Points of Interest**
As a user, I want to view nearby outdoor points of interest around my current campus, so that I can easily discover places such as restaurants or coffee shops close to me.
[Epic on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/5)

**User Stories**:
### 1. **User Story 6.1: View Outdoor POIs on Campus Switch**
As a user, I want outdoor points of interest to update when I switch campuses, so that I only see POIs relevant to the selected campus.

**Acceptance Test:**
- Given the system displays outdoor POIs and the app supports both SGW and Loyola campuses
- When I switch between the SGW and Loyola campus maps
- Then the outdoor Points of Interest (POIs) displayed on the map will update to show POIs near the selected campus

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/27)

### 2. **User Story 6.2: Distinguish POIs from Campus Buildings**
As a user, I want outdoor POIs to be visually distinct from campus buildings, so that I can easily tell them apart on the map.

**Acceptance Test:**
- Given the map displays both outdoor POIs and campus buildings
- When I view the map overlay
- Then the outdoor POIs are visually distinguishable from the campus buildings

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/28)

### 3. **User Story 6.3: Search POIs by Distance Range**
As a user, I want to filter outdoor POIs by distance, so that I can find locations close to my current position or a selected building.

**Acceptance Test:**
- Given the distance to POIs is calculated from my current location or a selected building
- When I specify a distance range for the search (e.g., nearest, within X meters)
- Then the system displays only the POIs located within the selected distance range

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/29)

### 4. **User Story 6.4: View POI Details**
As a user, I want to view basic information about a POI, so that I can decide whether to visit it.

**Acceptance Test:**
- Given the system displays outdoor POIs on the map
- When I click on a Point of Interest (POI)
- Then a pop-up or info panel opens, displaying at least the name and location of the POI, and I can close the pop-up easily

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/30)

### 5. **User Story 6.5: Get Directions to a Selected POI**
As a user, I want to get directions to a POI, so that I can navigate to it easily.

**Acceptance Test:**
- Given my starting point for directions defaults to my current location
- When I select a Point of Interest (POI) as my destination
- Then the system displays the directions to the POI on the map

[Story on Github](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/31)

# **ARCHITECTURE**
We have chosen a hybrid architectural style, mixing both layered and modular to develop the Campus Guide application. There are a few reasons why we decided to settle on this style, one of which is the separation of concerns. By isolating the software into layers, testing will become much easier along with developing since any errors will be encased within the layer, and thus won’t affect other work. Furthermore, since we’ll be working with one codebase, it will be better to organize our code with the following layers:


- Presentation layer: For UI/visualization to the user
- Application layer: For backend logic
- Data layer: For handling info from and to the database


The modular style comes in within each layer, where we plan to organize the code via the modules we will be implementing. Each feature will correspond to a module, and we’re hoping to keep our codebase along with each sprint organized via the usage of this hybrid architecture.


The details of the architecture and the content of our code and database will be explained in the following section, along with the frameworks and libraries used.


# **DOMAIN MODEL**
<img width="4000" height="1200" alt="DomainModelSoen390 drawio" src="https://github.com/user-attachments/assets/36788b75-b9cc-4efd-94e7-9036e8556ee9" />

# **COMPONENT DIAGRAM**
<img width="1337" height="755" alt="component_diagram" src="https://github.com/user-attachments/assets/a87a7d5f-1157-4ce1-ae1a-03bba101c0ab" />

# **ER DIAGRAM**

# **CLASS DIAGRAM**
<img width="1362" height="944" alt="Class_Diagram" src="https://github.com/user-attachments/assets/9953be69-1446-433a-972e-77b89c63723d" />

# **DESIGN PATTERNS**
##  **Strategy Pattern**

We decided to use Strategy pattern because the application needs to support multiple navigation methods, such as public transportation, walking, driving, shuttle service and indoor & outdoor routings. Although the Google Map API provides routing for these modes, each navigation method still requires different handling within the application.
By using a strategy pattern, each navigation method is placed in its own class. This helps keep the routing logic well organized and avoids long and complex if-else statements. Although each of these methods uses different logic, they all have the same common method/objective which is finding directions from one place to another. 
Overall, this design pattern allows the application to easily switch between different navigation methods at runtime, making the system easier to read, understand and maintain.

##  **Facade Pattern**

We decided to use the Facade pattern because the application relies on multiple services, such as the Google Maps API, Google Calendar API etc. where each has its own methods. By using the Facade pattern, all complex APIs are hidden behind one simple interface (facade class). This allows the application to use external services without needing to know how they work internally, therefore the code becomes easier to read and maintain, since any changes to an API only require updates to the facade class. This also reduces coupling between components, making the system easier to extend. 

# **EXTERNAL LIBRARIES**

**Location Services Investigated libraries:**

- react-native-geolocation-service 
- expo-location https://docs.expo.dev/versions/latest/sdk/location/


For location services we opted for **react-native-geolocation-service**
because it provides more accurate and reliable location tracking than the built-in geolocation API. It is actively maintained and offers better control over permissions and background location updates.

**expo-location** was investigated ,however, it introduces an additional dependency and since our project is based on a standard React Native workflow, using Expo would increase complexity and reduce flexibility. 


**Outdoor Directions Investigated libraries:**

- Google Maps API
- react-native-maps

For outdoor directions, we selected the **Google Maps API** due to its high accuracy, real-time data support, and familiarity. The API provides reliable routing for multiple transportation modes, which aligns with the requirements of the application, since we need to provide navigation guidelines using public transport as well.

**react-native-maps** was investigated as a mapping library, but it does not provide routing logic by itself. Its responsible for map rendering and displaying markers/paths, therefore, it must be paired with an external directions API unlike Google Maps API.

**Calendar Integration Investigated libraries:**

- Concordia Open Data API
- Google Calendar REST API

Since most students already manage their schedules using Google Calendar , the data retrieved is more likely to be accurate and up to date, which reduces the risk of relying on outdated or incorrect information. In addition, because many students are already familiar with Google Calendar, this choice allows for a smoother transition and a more reliable user experience. 
Choosing Google Calendar API also reduces our dependency on Concordia’s Open Data API, whose data structure and update frequency are less familiar to us and could introduce uncertainty in data quality. Finally, the Google Calendar API offers more comprehensive documentation, making it easier to implement  compared to Concordia’s Open Data API.


# **USER INTERFACE DESIGN**

## Personas

<img width="1920" height="1080" alt="1" src="https://github.com/user-attachments/assets/aebd6baf-f0d5-4718-a4ab-ad828f802864" />

<img width="1920" height="1080" alt="2" src="https://github.com/user-attachments/assets/73529258-4d1f-4eab-a9d8-2860fe0a8895" />

<img width="1920" height="1080" alt="3" src="https://github.com/user-attachments/assets/5dfe5320-fbe0-4391-9b22-bdd52e1942df" />

<img width="1920" height="1080" alt="4" src="https://github.com/user-attachments/assets/f54b1dde-f3da-4a24-90a2-82995a53a056" />

## Equity & Accessibility
After researching user needs, we found a few features that would help make our website more accessible for users. They are either audio oriented or visuals oriented, and a few miscellaneous ones.

Visual wise, it’s good practice to have bigger text and button sizes for visibility and clickability. Another one is to have high contrast between the text and the background to increase readability, and to use color combinations that won’t disadvantage colorblindness or similar disabilities. Spacing is also important in order to not crowd the screen. Lastly, there should be some warning or reducing animations, flashing and anything that can cause motion sensitivity.

Audio wise, videos and audio short should have transcript text and adjustable playback speed for more people to be able to access the content. Images and buttons should have descriptions, or “alternate text”, to support screen readers. A more ambitious feature that we likely can’t add would be real time guidance (like map apps reading out “turn left in 50m”), it would have to be adapted to indoors directions, but would be amazing to have. Another one would be to support voice commands, however that one might also be out of the team budget and time (especially if AI is required).

Other miscellaneous features that should be considered are multiple language options for the website to reduce language barriers. Another thing people often struggle with are captchas, and to help the users, they should give feedback or have other verification alternatives to allow access.

In general, for our project, we have opted to ensure the usage of high contrast between text and background color in our UI. It will make the application more accessible for those who struggle with seeing colors, and along with large icons and buttons, it will ensure that even the visually impaired can use our service.

# **UI MOCKUPS**
## View different campus maps (Loyola and SGW)

<img width="657" height="639" alt="US-1 1 View different campus maps (Loyola and SGW)(2)" src="https://github.com/user-attachments/assets/60cbaec1-d257-4add-9286-a9c3480cd953" />

## Explore the campus map

<img width="657" height="639" alt="US-1 2 Explore campu(1)" src="https://github.com/user-attachments/assets/9f430bbc-d7b0-421e-bd0f-212dc408fc29" />

## Distinguish SGW and Loyola campus building from local/city buildings
<img width="657" height="639" alt="city buildings" src="https://github.com/user-attachments/assets/8e24519e-b4c3-42a4-bcfe-020a8d5b5a52" />


## Enable current location on the map

<img width="657" height="639" alt="US-1 4 Enable current location on the map(1)" src="https://github.com/user-attachments/assets/14e4f3c3-9997-40e4-8ed6-026521d940f1" />

##  View detailed building information
<img width="657" height="639" alt="US-1 5 View detailed building information(1)" src="https://github.com/user-attachments/assets/9399743a-cfb8-4662-9bdf-5e09198ab988" />

# Adittional UI mockup ideas
<img width="197" height="426" alt="Loading" src="https://github.com/user-attachments/assets/ada7902f-af8e-481c-bfa1-eae786455071" />
<img width="197" height="426" alt="iPhone 16 - 5" src="https://github.com/user-attachments/assets/47a3d352-78f6-4af7-b21c-9b42a064f0d3" />
<img width="197" height="426" alt="burger-open" src="https://github.com/user-attachments/assets/62a57eca-9fcc-4d1f-a2af-f1536024c574" />
<img width="197" height="426" alt="Map view 2" src="https://github.com/user-attachments/assets/1a877839-ec93-4a32-a988-442b7d50b557" />
<img width="197" height="426" alt="Map view 1" src="https://github.com/user-attachments/assets/803ff5ca-26ec-478d-ac24-bb3b35109058" />
<img width="197" height="426" alt="Option Page" src="https://github.com/user-attachments/assets/71732f29-09c5-41f6-8f31-11068cfce5bc" />
<img width="197" height="426" alt="Available routes display" src="https://github.com/user-attachments/assets/ae51ecff-2478-47c2-9f7c-22bb76bad21f" />

### Sprint Retrospective

[Wiki page Sprint 1 Retro Jan 12 - Jan 25](https://github.com/SOEN390-Winter2026/Where2Go-Project/wiki/Retrospectives#sprint-1-retro-jan-12--jan-25)
