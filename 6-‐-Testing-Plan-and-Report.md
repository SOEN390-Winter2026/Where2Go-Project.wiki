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

# Test Code Coverage

### Test Code Coverage Results [Sprint #]

<p align="center">
  <img src="https://github.com/user-attachments/assets/e35bbe1d-8be7-4bf7-95df-ed4dd9761ada" width="900" alt="Code Coverage"/>
</p>

# Acceptance Testing

# System/End-2-End Tests

# Usability Testing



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
