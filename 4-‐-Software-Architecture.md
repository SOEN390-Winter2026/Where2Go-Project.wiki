# **ARCHITECTURE**

### **Update (Feb 08 2026)**
We have **updated the architecture** of the Campus Guide application. While we initially used a hybrid layered-modular style, we have decided to switch to a **microservices-inspired modular approach**, focusing on decoupled modules that communicate through well-defined interfaces. This change was made because of multiple reasons.

First of all, we are using multiple third-party services for our application, such as Google Maps and Google Calendars. We thought that isolating the used APIs based on the services they provide will help in organizing our code, and in increasing maintainability and scalability of the project. This also ensures fault isolation where if a single service fails, we ensure our app is still usable. 

Second of all, we realized that although layered is helpful for isolating UI components and backend logic, there really is only two layers to think about. The key aspect of our project is using APIs to render the necessary services, and our backend logic will mainly be interactions with these microservices. This is why we want to shift the focus of our architecture to a microservices one. We also realized that, in the long run, we won't be needing a database as everything will be kept in the code itself. Thus, thinking about isolating additional code into a database layer will be pointless.

Lastly, because we are also doing heavy testing, we want to keep them organized via the services being tested. This helps with the overall CI/CD testing, in which a layered and modular architecture wouldn't be useful in decoupling these tests. Testing will become even simpler with this architecture since instead of encasing them in a layer, we separate them even further via the service.

The following image shows a simplified diagram of our architecture.

<img width="900" height="363" alt="Microservices Diagram" src="https://github.com/user-attachments/assets/319f88e1-e6af-4af9-84fd-e28e8f22ac72" />

Additional info can be found at the bottom of the page.

---

We have chosen a hybrid architectural style, mixing both layered and modular to develop the Campus Guide application. There are a few reasons why we decided to settle on this style, one of which is the separation of concerns. By isolating the software into layers, testing will become much easier along with developing since any errors will be encased within the layer, and thus won’t affect other work. Furthermore, since we’ll be working with one codebase, it will be better to organize our code with the following layers:


- Presentation layer: For UI/visualization to the user
- Application layer: For backend logic
- Data layer: For handling info from and to the database


The modular style comes in within each layer, where we plan to organize the code via the modules we will be implementing. Each feature will correspond to a module, and we’re hoping to keep our codebase along with each sprint organized via the usage of this hybrid architecture.

The details of the architecture and the content of our code and database will be explained in the following section, along with the frameworks and libraries used.


# **DOMAIN MODEL**
<img width="2522" height="1372" alt="Soen390DomainModel drawio (1)" src="https://github.com/user-attachments/assets/26dbbbcc-2def-4495-b107-f055d3f192a8" />


[Soen390DomainModel.pdf](https://github.com/user-attachments/files/25476737/Soen390DomainModel.pdf)

# **COMPONENT DIAGRAM**
<img width="1280" height="695" alt="image" src="https://github.com/user-attachments/assets/f57c1d9c-aa99-40c6-867d-5ebdd9083c2a" />

[Google Drive Link](https://drive.google.com/file/d/1pnrXVqD318pOYCYwssSscj2A15rhp7HK/view)

# **CLASS DIAGRAM**
<img width="1361" height="944" alt="CD-Page-4 drawio" src="https://github.com/user-attachments/assets/5d1a52e1-9e8d-4184-a731-d7a0f397a686" />

[Class Diagram.pdf](https://github.com/user-attachments/files/25704144/Untitled.Diagram.pdf)

# **DESIGN PATTERNS**
##  **Strategy Pattern**

We decided to use Strategy pattern because the application needs to support multiple navigation methods, such as public transportation, walking, driving, shuttle service and indoor & outdoor routings. Although the Google Map API provides routing for these modes, each navigation method still requires different handling within the application.
By using a strategy pattern, each navigation method is placed in its own class. This helps keep the routing logic well organized and avoids long and complex if-else statements. Although each of these methods uses different logic, they all have the same common method/objective which is finding directions from one place to another. 
Overall, this design pattern allows the application to easily switch between different navigation methods at runtime, making the system easier to read, understand and maintain.

Related PR: https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/212

<img width="1173" height="912" alt="Gemini_Generated_Image_jazlu9jazlu9jazl" src="https://github.com/user-attachments/assets/924381ea-f324-486f-90b3-e4d2caff0d32" />



##  **Facade Pattern**

We decided to use the Facade pattern because the application relies on multiple services, such as the Google Maps API, Google Calendar API etc. where each has its own methods. By using the Facade pattern, all complex APIs are hidden behind one simple interface (facade class). This allows the application to use external services without needing to know how they work internally, therefore the code becomes easier to read and maintain, since any changes to an API only require updates to the facade class. This also reduces coupling between components, making the system easier to extend. 

Related PR: https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/214

/root<br>
├── App.js                     <-- Client (uses routeServices)<br>
├── /services                  <-- Facades<br>
│   ├── routeServices.js       <br>
│   └── eventServices.js<br>
└── /strategies                <br>
    ├── NavigationStrategy.js  <br>
    ├── DefaultStrategy.js<br>
    ├── ShuttleStrategy.js<br>
    ├── TransitStrategy.js<br>
    └── WalkingStrategy.js<br>

##  **Template Method Pattern**

The Template Method pattern defines a skeleton algorithm in a base component, deferring certain steps to subclasses. Because React doesn't have classical inheritance for components, the pattern is adapted using prop injection instead of method overriding. The topSection prop plays the role of the overridden abstract method where it's required (enforced by isRequired), and each "subclass" component is solely responsible for defining it. The base component never needs to know what's inside it, it just renders it in the right place within the fixed skeleton. Here's how it has been implemented:

Template: SideLeftBarBase

[ topSection ] <-- abstract / variable slot

[ disability btn ] <-- concrete / always present

[ POI btn ] <-- concrete / always present

Subclasses: SideLeftBar & IndoorSideLeftBar

Each one builds a different topSection and hands it to the base. Code looks like this for the following:

SideLeftBar:

`const topSection = (`

  `<>`

    `<Pressable ...>  {/* campus switch */} </Pressable>`

    `<Pressable ...>  {/* live location */} </Pressable>`

  `</>`

`);`

`return <SideLeftBarBase topSection={topSection} ... />;`

IndoorSideLeftBar:

`const topSection = (`

  `<>`

    `<Pressable ...>  {/* back */} </Pressable>`

    `<Pressable ...>  {/* search */} </Pressable>`

  `</>`

`);`

`return <SideLeftBarBase topSection={topSection} ... />;`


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

## NEW ARCHITECTURE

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

