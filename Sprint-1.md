# **INTRODUCTION**

# **REQUIREMENTS**
* Feature Choice 
These are the reasons accompanied by the research regarding why we have chosen the usage of Google Calendar over the usage of Concordia’s Open Data API.
1. Higher accuracy: Since most students maintain their own Google Calendar , its more likely to be more accurate and reduces the risk or outdated/incorrect data
2. Easier transition/more reliable : Lots of students already use Google calendar so this will make for an easier setup
3. Less dependency on Concordia Open Data API: We are unfamiliar with the institutional data and its quality which could affect UX
4. Better Documentation for Google Calendar API

# **BACKLOG** 
**EPIC 1 - Feature #1: Explore the campus map **
As a Concordia student, I want to view both SGW and Loyola campus maps, so that I can distinguish and navigate between the campus buildings using my live location.
**Acceptance tests:**
... (change format)

**EPIC 2 - Feature #2: Outdoor Directions**
As a Concordia student, I want to get outdoor directions between Concordia buildings, so that I can navigate between campuses using my preferred transportation method.

User Stories:	
1. **User Story 2.1: Manual building selection on the campus plan**
As a User , I want to select my starting location and destination by typing a name or tapping a building, so that the system can calculate valid routes between them
		
**Acceptance test:**
- Given I am viewing the map interface
- When I select “Starting Location” and “Destination”, and type in the name of the      building or tap the building on the map
- Then the system should use these coordinates to find all the possible routes

2. **User Story 2.2: Using current location as starting point**
As a User , I want to use my device’s live location as the starting point for navigation  , so that I don’t have to manually type in where I am as a starting location

**Acceptance test:**
- Given I am currently on campus with location service enabled
- When I choose to use my current location as a starting point  and set my destination
- Then the system should use the coordinates of my current location as a starting point for the routes

3. **User Story 2.3: Viewing standard transport and Shuttle bus **
As a User , I want see travel options including Concordia’s shuttle bus and all the other options Google maps offers, so that I can choose the fastest and most convenient way to go to my destination.
	
**Acceptance test:**
- Given I selected a start and destination building
- When I request direction to my destination
- Then the system should display the real-time possible ways to get to my destination using Google Directions service and Concordia Shuttle

3. **User Story 2.4: Displaying chosen route on map**
As a User , I want the system to highlight my selected route on the map overlay, so that I can visually follow the way to my destination

**Acceptance Test:**
- Given the possible routes are displayed
- When a user selects one route
- Then the system should update the map overlay and show the chosen route to the destination

4. **User Story 2.5: Handling unavailable routes**
As a User , I want the system to notify me when a route cannot be calculated  , so that I am not left confused by a blank route list when navigation is impossible
		
**Acceptance Test:**
- Given I have selected a start and destination building
- When there are no available or valid routes generated
- Then the system should display a clear error message

**EPIC 3 - Feature #3: Generate Directions to my next class**
As a Concordia student, I want to access my Google Calendar and retrieve information for my courses, so that the application can generate directions to my next class
... (change format)

**EPIC 5 - Feature # 5: Indoor Directions**
As a User, I want to be able to get directions between buildings on the same campus, so that I can navigate between rooms of the same building or rooms between different buildings.
User Stories:
... (continue)

**EPIC 6 - Feature #6: Outdoor Points of Interest **
...(change format)

# **ARCHITECTURE**
Overview of the architecture 

# **DOMAIN MODEL**

# **COMPONENT DIAGRAM**

# **ER DIAGRAM**

# **CLASS DIAGRAM**

# **DESIGN PATTERNS**

# **EXTERNAL LIBRARIES**

# **USER INTERFACE DESIGN**
Personas

# **UI MOCKUPS**
