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

### Unit Test Results [Sprint #]
<p align="center">
  <img src="https://github.com/user-attachments/assets/fc8dabcb-0685-4c12-90c8-b5fe2d8ce127" width="900" alt="Unit test" />
</p>

To access the complete report, click the file below:

[Where2Go Test Report.pdf](https://github.com/user-attachments/files/25403224/Where2Go.Test.Report.pdf)


# Test Code Coverage

### Test Code Coverage Results [Sprint #]

<p align="center">
  <img src="https://github.com/user-attachments/assets/e35bbe1d-8be7-4bf7-95df-ed4dd9761ada" width="900" alt="Code Coverage"/>
</p>

This coverage report indicates the percentage of tests that are implemented to cover all features and functions. These tests have covered all parts of each page, which most of them are at 100%. The ones that are not, some tags are not fully functional and its feature is not yet implemented.

# Acceptance Testing

# System/End-2-End Tests

# Usability Testing
## 6.5.1 Metrics
To evaluate the usability of our campus navigation app, we will use the following metrics:

###  **Completion rate**
Completion rate measures the percentage of users who successfully complete a task.
The rate can be calculated by using the following formula:
> Completion rate = (Number of successful users / Total number of users) x 100

We want the completion rate to be as high as possible

Example:
"How many users successfully found a building?"

### **Number of errors**
These errors are different from bugs or technical errors. This metric refers to the number of errors a user makes while performing the given tasks. 
These errors we can be categorize into two types: 
1. Slips - small errors that happen by accident, such as typing the wrong letter or pressing the wrong button.
2. Mistakes - when users misunderstand how the app works, because the design is confusing
The number of errors can be calculated by counting all mistakes a user makes while completing a task. A lower number of errors indicates better usability.

Example:
"Pressing the wrong button or failing to find the campus toggle"

###  **Duration metric**
Measures how long it takes a user to complete a task. A shorter task time indicates a more efficient design. Duration metric can be calculated by using the following formula:
> Task time = End time - Start time

###  **Satisfaction metric**
This metric measures how satisfied users are with their overall experience while using the product. It is usually collected using short survey. A commonly used method is the System Usability Scale (SUS), where users answer 10 simple questions and rate them from 1 to 5 point scale. 

## 6.5.2 Tools/Methodology
1. The team will conduct moderated remote usability testing sessions. Participants will be given predefined tasks to complete using the application while their interactions are observed and recorded. Testing sessions will be conducted via video conferencing tools (discord, teams, zoom, e.t.c).
The application will be distributed using Expo Go in tunnel mode, allowing participants to access the application on their personal devices without requiring app store deployment.

##6.5.3 User Group Characteristics
Participants will primarily consist of Concordia University students, as they represent the main target audience of the Campus Guide application. The study will include 5–7 participants with a mix of technical and non-technical backgrounds to ensure diverse usability feedback.




// Info to organize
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



** Testing**
Jest : https://docs.expo.dev/develop/unit-testing/
- frontend - where2go folder contains test
- In vscode terminal, run
- `cd frontend/where2go `
- `npm install supertest --save-dev`
- `npm test`
- The terminal should tell you if the tests passed or not
Current unit test coverage includes:

**Maestro**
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


Framework and libraries
https://github.com/react-native-maps/react-native-maps/blob/master/docs/polygon.md
