# **INTRODUCTION**
Sprint 2 consists of implementing the features of the first core requirement, which is [Explore the campus map](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/1). Some documentation has been refactored and edited in order to properly align with our work and the project theme. All of it will be explained in this section below.

# Mockups for next Sprint
##  Manual building selection on the campus plan 
<img width="657" height="639" alt="Frame 7" src="https://github.com/user-attachments/assets/648eb720-5726-4fe2-8498-af1f16596023" />

## Viewing standard transport and Suttle bus
<img width="657" height="639" alt="Frame 8" src="https://github.com/user-attachments/assets/be34632b-6b48-428b-9d86-cb56a09b2093" />

## Displaying chosen route on map 
<img width="657" height="639" alt="Frame 9" src="https://github.com/user-attachments/assets/848bde40-6cb0-47fb-9747-29344c6844a2" />

## ARCHITECTURE

### General Description

After discussing the need for an architectural change, the team concluded that a **Microservices Architecture** is better suited for our project. Microservices consist of a collection of small, independent services that together form a large-scale application. Each service is responsible for a specific functionality and can be developed, deployed, and maintained independently.
By separating the application into independent services, changes or failures in one service do not directly impact others. This architecture promotes scalability, maintainability, and fault isolation. The primary goal of microservices is to clearly define and enforce the single responsibility of each service while enabling faster and safer development cycles.

### Implementation

In accordance with the **Single Responsibility Principle (SRP)**, each service must have one clear purpose. This principle applies not only to services but also to files, classes, and functions. Each file should focus on a single responsibility, making the system easier to understand, test, and maintain.

This approach has already been applied in our project. For example, the left sidebar responsible for displaying map-related features is separated from the menu bar used for navigation between campuses and buildings. By organizing these features into distinct files and components, team members can work on their assigned tasks without disrupting others, resulting in faster development and fewer merge conflicts.

This principle should be consistently applied across both the backend and frontend.

On the backend, files should be organized based on purpose. For instance, the map.js file is responsible for retrieving campus and building coordinates used to display markers on the map. In future sprints, a separate file such as googleCalendar.js will be introduced to handle calendar data and event retrieval. This separation ensures that each backend service remains focused and easy to extend.
Similarly, the frontend should follow the same organizational structure. Since frontend components are often tightly integrated, careful separation is essential to avoid confusion and unintended side effects. Currently, the project already follows this practice by separating test files from source code and grouping functionalities into appropriate folders. This structure improves readability and makes the codebase easier to navigate.

From a coding perspective, code within each file should also be well-organized and readable. Related logic should be written in consecutive blocks rather than scattered throughout the file. Proper commenting further clarifies the purpose of each section of code, making debugging and future modifications easier.

Adopting a Microservices Architecture will significantly support our development throughout all sprints. It enables CI/CD integration, promotes agile development, and reduces the risk of failures spreading across features. By isolating responsibilities at both the service and code level, the team can build a more scalable, maintainable, and resilient application.


### Sprint Retrospective

[Wiki page Sprint 2 Retro Jan 26 - Feb 8]()
