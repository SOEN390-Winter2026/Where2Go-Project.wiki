# Sprint 1 Summary

For our first sprint, the general project has been defined along with the software architecture presented [here](https://github.com/SOEN390-Winter2026/Where2Go-Project/wiki/Software-Architecture). In the following document, the UI along with created user stories will be presented.

We focused on planning and initial design of the mobile application Where2Go, with emphasis on app foundation and user interface. During this sprint, our team worked on defining the overall direction of the app. We discussed and finalized the technology stack, selecting React Native as the framework to support cross-platform development (IOS and Android). We also discussed the system architecture and design patterns that will be used throughout the application. 

A major part of the sprint was creating UI mockups using Figma, which helped us to visualize the layout and overall look of the application along with writing epics and user stories to clearly define user needs and functionality. 

### Challenges & Adjustments 
We spent more time than expected deciding framework and architecture, which pushed back some implementation-related stories and because of this, the coding part was moved to the next sprint. 

### Sprint 1 Retro (Jan 12- Jan 25)

Sprint 1 was all about doing preparation work. Diagrams, explanations, and mockups were drawn, written, and designed. No user stories have been created to describe the sprint since we associated them more to technical components of the project, such as writing code. However, because this is our first sprint and our first work as a team, there are comments explained below of how things went.

Keep doing:
- Lots of communication. The team is very communicative when it comes to accomplished tasks. In other words, the moment we finish a task, we update the team about it so everyone knows a bit of where the project is at right now. We need to keep up the great work and be as active as possible in the currently used communication channel (our group Discord).
- Volunteer for work. When distributing work, there was always a person that volunteered to take up the work, and it is really enjoyable as the team lead does not need to appoint a random individual to it. It feels like everyone wants to contribute and it drags the team morale up!
- Cowork is nice! There have been times when someone realized they were unable to finish the work, so they asked for help from others. It’s really nice that everyone is happy to help each other.
- Task distribution & meetings to distribute those tasks should continue. These meetings have been very helpful to understand the project and the progress. It’s also very useful to know who exactly will be in charge of what so that we can either lend a hand or request aid from them when required.
- Polls when deciding numerical values (e.g. availabilities). Throughout Sprint 1, a lot of polls have been created. For example, there were a few polls used to decide the technology stack, the times to schedule a meeting or the story points. These are super useful as one may need to leave a meeting early or are unavailable to attend at all. They just have to vote whenever they are free.

Start doing:
- Scrum meetings twice a week. There haven't been any consistent meetings throughout the week. During sprint 1, because there was a lack of consistency in meetings, we decided to implement Scrum meetings. Because everyone has things to attend to, it is very difficult to coordinate with the entire team so we have opted for two Scrum meetings a week. There is a when2meet link that, one filled by everyone, will be the deciding factor of the times of these meetings.
- Code review -> set up a meeting time. Another useful weekly meeting is a code review, which is part of the Agile method. We want every team member to be able to share their code knowledge and discuss code to see where it can be refactored or, if there are bugs, debug together.
- At some point, meet with the entire team for co-work and team bonding. This is a rather optional but good point. A team member had suggested meeting up in person just to know how everyone is like, whether it is to work in parallel or to get more comfortable as a team. This type of meeting would encourage members to interact more with one another, and may enhance overall team communication.

Stop doing:
- Keep track of tasks so that you don’t forget any. There have been a few moments when a team member had a lot of tasks left to do, and because they didn’t organize properly, they either ended up doing it last minute or leaving the work for another team member to do. Since sprint 1 was about UI and documentation, it didn’t matter as much, but once we start coding, this might become an issue. Thus, it is important for everyone to remain organized or give a task away early so that nothing is done last minute.

Do more of:
- Reach out when help is needed for understanding the usage of stuff. This is essentially the issue of, when one is unfamiliar with a technology, they don’t reach out to the more knowledgeable people to help out. An example is with figma. Some team members had never used figma before, and it took a while for them to ask for help, if they even ended up asking. As a team, we need to help each other when needed, and not be ashamed to ask for it. Thus, team members should not hesitate to ask for tips and tricks when needed.

Do less of:
- Nothing to note here.


# Sprint 2 Summary

Sprint 2 consists of implementing the features of the first core requirement, which is [Explore the campus map](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/1). Some documentation has been refactored and edited in order to properly align with our work and the project theme. All of it will be explained in this section below.

### Challenges & Adjustments 

The sprint 2 focused on implementing the core functionalities of our navigation application. These features improved the usability of the application and enhanced the overall user experience. To start off, we updated the UI mockups for epic 1, as per the product owner suggestions and feedback, and designed the initial interfaces of our app. 

The implemented features include Landing page ( connected through user google account and a skip button), a Questionnaire Page to identify the user status (Student, Teacher or Visitor) and the Loading page to improve user experience during data fetching. More complex features such as viewing the Google map, detecting live location and distinguishing the campus vs city building and finally a toggle button were also implemented throughout this sprint.

A major functional enhancement in this sprint was the implementation of distinguishing campus building from city buildings. This feature ensures to visually identify Concordia campuses (both SGW and Loyola) locations on the map. We implemented it by highlighting the buildings in boxes and additionally putting pins on each building. These pins, once you click on them, displays additional information on the building such as name and link to redirect the user to the Concordia website. 

Challenges: 
Testing and test coverage were particularly time-consuming and required significant effort to ensure reliability.
UI consistency across different pages required extra coordination between team members.
Some implementation challenges were encountered while integrating map rendering with building highlighting, which required additional debugging and refinement.

** US-1.1 View different campus maps (SGW and Loyola)**
As a user, I want to switch between SGW and Loyola campus maps, so that I can view the correct campus layout.

What’s been done:
- Set a pin located at both campus locations 
- Created a toggle in the side bar menu allowing fast recentering to either campus

Framework and libraries
https://github.com/react-native-maps/react-native-maps/blob/master/docs/marker.md

Product owner addition:
The pin is only used by us to set the location, make it invisible to the user

** US-1.2 Distinguish SGW and Loyola campus buildings from city buildings**
As a user, I want to visually distinguish Concordia buildings from city buildings, so that I can easily identify campus locations.

What’s been done:
- Visual map highlight for buildings of concordia campus in burgundy red
- Popup with information on building

![image0](https://github.com/user-attachments/assets/27850101-2715-46a5-86d8-392c16a9a917)

Framework and libraries
https://github.com/react-native-maps/react-native-maps/blob/master/docs/polygon.md

** US-1.3 Enable current location on map**
As a user, I want to see my live location on the campus map, so that I know where I am relative to nearby buildings.

What’s been done:
- The side bar menu has a location icon
- The location icon, after clicking, will prompt the user for location access permission (if not previously agreed), and once permission is given, the map will have a blue marker at the user’s location.

Framework and libraries
https://github.com/react-native-maps/react-native-maps/blob/master/docs/polygon.md

Product owner addition:
- If user's current location is in a building, the building's highlight changes color

** US-1.4 Detailed building information**
As a user, I want to access detailed information about a building, so that I can obtain relevant details about it.

What’s been done:
- Clickable pins with popups over every building, the pop up provides information overview (only works on IOS) 
- Pop up link allows user to go to the official Concordia site for more information on the building

Framework and libraries
https://github.com/GoktuqCan/react-native-maps-touchables

Fixes to do:
- Make the pop up work in Android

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

### Sprint 2 Retro (Jan 26- Feb 8)

Sprint 2 was about implementation the first feature, which was about [adding an outdoor map and highlighting buildings](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/1). This was the first sprint in which we added code, and it was quite a bumpy ride so there are a lot of things that were discussed during the meeting.

Keep doing:
- Helping each other. A good example of this was when we were all figuring out how to set up an emulator on our computers. We did not hesitate to reach out to one another if help was required to  set it up, and we always answer each other when there is a question asked in our Q & A Discord channel. This is something we should keep doing.
- Communicate on our Discord. We have an updates channel and people are often sending screenshots of their progress. This helps teammates destress because they have knowledge of the current state of tasks they are potentially waiting after for their own tasks. As a team, we want to ensure that communication is at it's highest level and constantly sending updates plays a part in this.
- Keep using the PRs channel on our Discord. We have this channel specifically for sending and discussing PRs, and it has come in handy when it comes to bringing attention to a PR. We discussed about continuing using this channel.

Start doing:
- More time spent on PRs. Lots of PRs have very simple comments, not keeping track of the back and forth conversations that happened off of Github, if they even happened. We have discussed about starting to add more content into PRs when reviewing them. We also shouldn't just test functionality, but we should also read the code and see if it can be refactored or not. Also, we need to try to use more of Github's PR analysis functionalities, like the one where we can comment on a specific line of code. [This](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/64) PR shows an example of commenting on a line of code, a feature we need to use more. Finally, we also need to add screenshots of any conversation related to the PR that has leaked into Discord on Github to keep all of the history in one place.
- Initiative on documentation. The same individual had to start every documentation, but it should be a team task to start and continue documentation. Team members should help in keeping track of what is missing in the documentation. Tasks will also be created to help with this since some teammates will require a visual to remember to work on documentation.
- Test will be done by the person who writes the code. Initially, we were separating the tests from the written code, assigning different people for those tasks. Despite it not necessarily being wrong, it was highly recommended for us to make the person who writes the code write their own tests. This is not only because it's often done as an industry standard, but also because it will always be easier for a programmer to write tests for a code they know well, such as their own.
- Discord messages. Some of our team members use Discord way less than others. There tends to be a lot of conversations on our server, and because most of them are project related, it is recommended that everyone at least skims through the messages, even if it's a conversation that has nothing to do with them. This is because there might be discussion about a code issue that might end up relating to their own, so it's always good to just skim through messages and have an idea of what is going on with the team.

Stop doing:
- Wait before creating PR. Some of us had finished their code in advance, but for unknown reasons, they waited before doing a PR. This resulted in an accumulation of PRs, and we can't all approve them at once. We need the code to be added to the main branch _as we go_ and not everything at the same time.
- Leaving tasks last minute. A lot of our work in Sprint 2 was performed last minute, and it's also because some dependent tasks couldn't be started until then. We discussed that code should not be written last minute, and decided to settle on a **3 days grace period**. This is a team deadline where, for the 3 days prior an important deadline, there should not be any new code started. These 3 days before deadline should be reserved only for (1) wrapping up PRs, (2) Documentation, & (3) Refactoring and fixing bugs.

Do more of:
- SCRUM Board usage. Team members aren't using the board as often as they should be, resulting in inadequate burndown chart generation and additional stress on other teammates. This is because the board is used to keep track of the progress of each task, and it should be more often so that we know that the tasks are up to date in terms of current state. Looking at the board is definitely faster than having to send a direct message and waiting for a reply.
 
Do less of:
- Managing time badly. This course is important to all of us and we have discussed to have an improved time management until the end of the semester for at least this class. We want to achieve the highest grade possible, and this will mean that we will need to organize ourselves better, starting with the time management.





# Sprint 3 Summary