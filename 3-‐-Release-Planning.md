# Sprint 1 Summary

For our first sprint, the general project has been defined along with the software architecture presented [here](https://github.com/SOEN390-Winter2026/Where2Go-Project/wiki/Software-Architecture). In the following document, the UI along with created user stories will be presented.

We focused on planning and initial design of the mobile application Where2Go, with emphasis on app foundation and user interface. During this sprint, our team worked on defining the overall direction of the app. We discussed and finalized the technology stack, selecting React Native as the framework to support cross-platform development (IOS and Android). We also discussed the system architecture and design patterns that will be used throughout the application. 

A major part of the sprint was creating UI mockups using Figma, which helped us to visualize the layout and overall look of the application along with writing epics and user stories to clearly define user needs and functionality. 

### Challenges & Adjustments 
We spent more time than expected deciding framework and architecture, which pushed back some implementation-related stories and because of this, the coding part was moved to the next sprint. 

### Burndown

No burndown chart has been created for this sprint as no documentation tasks had been created at the time.

### Retrospective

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

| Story ID | Title | Status | Estimate | Link |
| :---     |    :---: |  :---: | :---:  | ---: |
| US-1.1  |  View Different Campus Maps (SGW & Loyola) |   Done* | 26 | [US-1.1](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/8) |
| US-1.2  |  US-1.2 Distinguish SGW and Loyola campus buildings from city buildings. |   Done | 12 | [US-1.2](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/9) |
| US-1.3  |  Enable current location on map. |   Done* | 15 | [US-1.3](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/10) |
| US-1.4  |  Detailed building information. |   Pushed to Sprint 3 | 15 | [US-1.1](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/11) |

*Although the features were completed, the tests were delayed and finished with a 1-2 days delay. The pipeline only started officially running at the end of the sprint.
**Total estimate: 80 points

### Challenges & Adjustments 

The sprint 2 focused on implementing the core functionalities of our navigation application. These features improved the usability of the application and enhanced the overall user experience. To start off, we updated the UI mockups for epic 1, as per the product owner suggestions and feedback, and designed the initial interfaces of our app. 

The implemented features include Landing page ( connected through user google account and a skip button), a Questionnaire Page to identify the user status (Student, Teacher or Visitor) and the Loading page to improve user experience during data fetching. More complex features such as viewing the Google map, detecting live location and distinguishing the campus vs city building and finally a toggle button were also implemented throughout this sprint.

A major functional enhancement in this sprint was the implementation of distinguishing campus building from city buildings. This feature ensures to visually identify Concordia campuses (both SGW and Loyola) locations on the map. We implemented it by highlighting the buildings in boxes and additionally putting pins on each building. These pins, once you click on them, displays additional information on the building such as name and link to redirect the user to the Concordia website. 

Challenges: 
Testing and test coverage were particularly time-consuming and required significant effort to ensure reliability.
UI consistency across different pages required extra coordination between team members.
Some implementation challenges were encountered while integrating map rendering with building highlighting, which required additional debugging and refinement.

### Burndown

<img width="691" height="365" alt="image" src="https://github.com/user-attachments/assets/aef759a0-1aef-41c2-b870-5b16d8302e97" />

### Retrospective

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

Goal: Implement the entirety of feature 2 which is about _Outdoor Directions_. We also want to implement most of the Outdoors POIs into our project, along with finishing all required tests and missing documentations from previous sprints.

| Story ID | Title | Status | Estimate | Link |
| :---    | :---: |  :---: | :---:  |  ---: |
| US-1.4  |  Detailed building information. |   Done | 15 | [US-1.1](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/11) |
| US-2.1  |  Manual building selection on the campus plan. |  Done | 16 | [US-2.1](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/6) |
| US-2.2  |  Using current location as starting point. |   Done | 13 |  [US-2.2](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/12) |
| US-2.3  |  Viewing standard transport and Shuttle bus. |   Done | 12 | [US-2.3](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/13) |
| US-2.4  |  Displaying chosen route on map. |   Pushed to Sprint 4 | 20 | [US-2.4](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/14) |
| US-2.5  |  Handling unavailable routes. |   Pushed to Sprint 4 | 13 | [US-2.4](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/15) |
| US-6.1  |  Search POIs by Distance Range |  Done | 17 | [US-6.1](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/29) |
| US-6.2  |  Get Directions to a Selected POI. |   Pushed to Sprint 4 | 19 | [US-6.2](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/31) |

**Additional Tasks (Tracked on an Excel Sheet)**

| Task | Responsible | Status | Description |
|---|---|---|---|
| Update Story Points | Yuna | Done | Assign story points to user stories to be implemented in Sprint 3 |
| Track Pull Request Reviews | Adriana | Done | Track quality of PR reviews and ensure teammates give relevant comments |
| Track Documentation | Oceane | Done | Ensure documentation is covered and assign teammates to documentation tasks fairly |
| Investigate Potential Design Patterns | Khujista | To do | Decide which design patterns to implement for Sprint 4, including why and where |
| Track Agile Planning | Jenna | Done | Ensure teammates stay on track, prioritize dependency-heavy stories, and close PRs quickly |
| Plan Sprint 4 | Jammie | Done  | Break down Sprint 4 user stories into tasks, assign teammates, and plan sprint work |
| Track UI Mockups | Aidana | Done  | Ensure UI mockups match current and upcoming sprint user stories; update or assign fixes if needed |
| Investigate Usability Testing | Ibti & Ella | Done | For Sprint 4: determine how usability testing will be conducted and set up required tools/infrastructure |
| Track System/UI Tests / Bug Reports | Steven | Done | Ensure manual system testing is performed, bug reports are documented on GitHub, and regressions are tracked before fixes |
| Investigate Indoor Navigation Options | Samuel | To do | Decide mapping/navigation options for Sprint 4 or 5 |

### Challenges & Adjustments 

After finishing Sprint 3, as a team, we have discussed about performing some refactoring for the next sprint along with the feature-related tasks. This is because we realized that in our files, it became rather hard to navigate because of the lack of folders and organization. We have also discussed about getting a better burndown chart by performing tasks earlier. Additionally, there was a struggled with getting PRs through. Some of them lasted way too long without getting to main, so we are looking into making that avoidable (view retrospective below).

For other remarks, we have started using an outside Excel sheet for tracking documentation tasks which will be important for future sprints. We are attempting to write down every relevant information and linking it to the Wiki in order to leave a trace of everything. We also discussed about the indoor mapping, where we want to stay organized and make sure all preparations are ready to be done for the next Sprint.

### Burndown

<img width="691" height="365" alt="image" src="https://github.com/user-attachments/assets/9c0f4a2c-6669-4d48-8e12-5ad65741d636" />

- Total Story Points: 127.0
- Completed Points (Sprint Velocity): 62.0
- Remaining Points: 65.0
- Progress: 49% by story points

### Retrospective

Keep doing:
- Co-work: We have been helping each other a lot, especially when people reached out to ask for help. This helps with the flow of work, keeping things on track.
- Sharing screen when code reviews: This has been done quite a bit during the sprint. Essentially, we discussed some of the written code by sharing our screens. This is something that we should keep doing because it helps with discussions and learning, and it shouldn't be reserved only for code reviews on Sundays. Whenever someone needs feedback on their code, the best way to communicate is via discord and screen sharing.

Start doing:
- 2 day PR limit: The moment you create a PR, your responsibility would be to make sure it gets into main within 2 days. This is because some PRs have been sitting unattended for a while because their owners have not been maintaining or keeping track of the progress of their PR. This slows down workflow and is inconvenient. Thus, we have decided on setting a rule where PRs can only be open for 2 days. The PR owner must be responsible for the reviewer's comments and approvals.
- When you miss a meeting, send an update to discord. We have three weekly meetings, and sometimes, things happen that prevent someone from attending one of them. However, because we also do standups in most of those meetings, we need to know everyone's progress, regardless of whether they attended the meeting or not. This is why individuals who miss a meeting should send an update to discord, informing the team about their tasks' status.
- The moment your branch hits main, let everyone know. This has not been done, and it's a very mundane yet important thing to do. Once a PR goes through, the owner of the PR should go on the #updates channel on the team's discord server and ping @everyone to inform them about the new update to main.
- Generate burndown before each meeting (3x week). This is to help the team keep track of how we are currently doing. Before each meeting, the team lead will generate the current burndown chart so the team can visualize how well or how bad we are doing. This is in hopes it will help team members start and finish their tasks earlier.

Stop doing:
- STOP WRITING NEW CODE NEAR END OF SPRINTS. 3 days before an important deadline such as end of sprint or end or release, no new code should be written. We want to reserve this area for refactoring, tests writing and wrapping up PRs. This was mentioned during the previous sprint's retrospective, but it wasn't respected. It has to be changed for the next sprint. 
- Last minute work. This has to be repeated since it was not respected. Some of the work has been initiated last minute, and it was hard to merge onto main because of the time constraint. **This should be avoided at all costs for the next sprints**.  ->  Created Google Sheets doc to help the team members who need assistance with time management and overall organization.

Do more of:
- Comment on PRs. The comments on PRs have increased, but they are still not enough. We need to see more interactions on the pull requests. We also need to move every vocal conversation into a PR comment format to display what was being talked about. -> We encourage the team to use the #prs channel only to send their PR link and link the reviewers, and keep all other discussion on the PRs themselves.
- SCRUM BOARD UPDATED MORE OFTEN. This affects the burndown chart and if a task is completed and in main, but not displayed on the SCRUM board, then it means that the burndown chart will be problematic. We have to have an accurate chart, and that is achieved by keeping the SCRUM board updated at all times.
- Keep better track of sprint subtasks. Initially, we had assigned sub-tasks for sprint 3 (view subtask table). We want to make sure that those are being done, so we are asking the team members to keep track of the new ones that will come out for the next sprint.
 
Do less of:
- Writing Junit tests for other people. Some individuals have been writing Junit tests for others. Although it is nice and helpful if someone doesn't have a lot of time, we wanted to keep the unit test writing to the owner of the code. Thus, we should avoid this more for the next sprints.


# Sprint 4 Summary

Goal: Have all resources ready for implementation of indoors mapping and directions along with the implementation of Google Calendars feature. We also wish to finish any non-finished work from Sprint 3.

| Story ID | Title | Status | Estimate | Link |
| :---    | :---: |  :---: | :---:  |  ---: |
| US-2.4 | Displaying chosen route on map | Done| 20 | [US-2.5](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/14) |
| US-2.5  |  Handling unavailable routes. |   Done| 13 | [US-2.4](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/15) |
| US-6.2  |  Get Directions to a Selected POI. |   Done | 19 | [US-6.2](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/31) |
| US-3.1  |  Generate Directions to my Next Class |  Ongoing  | 16 | [US-3.1](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/16) |
| US-3.2  |  View Upcoming Events From Multiple Calendars |  Done | 14 | [US-3.2](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/17) |
| US-3.3  |  Identify the location of my upcoming event |   Done | 26 | [US-3.3](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/18) |
| US-3.4  |  Save Calendars from Google Calendars | Done | 16 | [US-3.4](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/19) |
| US-3.5  |  Generate the Directions to my Next Event |   Done | 21 | [US-3.5](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/20) |
| 151  |  Collect Floor Maps |   Moved to Sprint 5 | 12 | [Issue 151](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/151) |

**Additional Tasks (Tracked on an Excel Sheet)**
| Task | Responsible | Status | Description |
|------|------------|--------|------------|
| Update Story Points | Samuel | Done| Assign story points to user stories to be implemented in Sprint 4. |
| Track Pull Request Reviews | Adriana | Done| Track quality of PR reviews and ensure teammates provide meaningful and constructive feedback on pull requests. |
| Track Documentation | Oceane | Done | Ensure all documentation is completed. Fairly assign documentation tasks, including Release 2 PowerPoint sections and additional wiki updates. |
| Implement Design Patterns | ~~Khujista~~ Steven | Done | Decide where selected design patterns will be implemented and guide teammates assigned to related issues. |
| Track Agile Planning | Jenna | Done | Ensure teammates stay on track, prioritize dependency-heavy stories, close PRs efficiently, and maintain a proper burndown chart. |
| User Stories Sprint 5 | Jammie | Done | Break down Sprint 5 user stories into smaller tasks, identify dependencies, and add UI mockups when necessary. |
| Track UI Mockups | Aidana | Done | Ensure UI mockups align with user stories and are properly linked in GitHub issues for the current sprint and Release 3. Update or reassign if needed. |
| Implement Usability Testing | Ella | Done | Ensure usability testing aligns with feedback, recruit volunteers, select a testing tool, and assign responsibilities as needed. |
| Track System/UI Tests & Bug Reports | Steven | Done | Ensure required tests are implemented and that bug reports are treated as regular tasks with assigned story points. |
| Acceptance Tests | Ibti | Done | Write detailed acceptance tests and ensure proper validation and approval. |
| Refactoring Setup/Tracking | Yuna & Samuel | Done | Track refactoring needs, coordinate assignments, and ensure dedicated refactoring pull requests are created. |
| Plan TODO Sprint 5 | Ella & Adriana | Done | Plan Sprint 5 tasks in GitHub Projects with proper breakdown, prioritization, and assignment. |

### Challenges & Adjustments 

After finishing Sprint 4, the team held a retrospective to discuss what went well and what needs to change going into Sprint 5. On the positive side, communication and collaboration have been noticeably stronger this sprint. Team members have been tagging multiple reviewers on pull requests, keeping track of their own PRs, and consistently linking issues to their corresponding PRs. These habits have contributed to a smoother workflow and should be maintained.

That said, a few challenges came up that need to be addressed. Attendance at meetings has occasionally been an issue, and more importantly, absent members have not always been sending updates to the team. Since our meetings include standups, missing one without any communication makes it difficult for the team to have insight on the progress of the project. Going forward, sending a Discord update when unable to attend is a firm expectation. On the technical side, the team has identified that commit history has become cluttered on some branches. As the codebase grows, this makes it harder to trace changes clearly. We have agreed to adopt a squash commit rule for branches with more than 4 commits before merging into main.

Finally, documentation and wiki work has repeatedly been left to the last minute, resulting in rushed and lower-quality output. For Sprint 5, documentation tasks will be tracked more actively and treated with the same priority as development tasks, with work distributed across the sprint rather than concentrated at the end.

### Burndown

<img width="695" height="349" alt="image" src="https://github.com/user-attachments/assets/97a06ea6-7f10-4050-a4a6-556a4feb3188" />

- Total Story Points: 180.0
- Completed Points (Sprint Velocity): 164.0
- Remaining Points: 16.0
- Progress: 91% by story points

### Retrospective 

Keep doing:

- Communication: The team has been communicating well throughout the sprint, whether it's asking for help, sharing updates, or letting the team know about blocks early. This should be maintained because it keeps everyone aligned and prevents issues from going unnoticed for too long.
- PR reviews, assigning multiple people as reviewers: Tagging multiple reviewers on pull requests has been a good habit. It ensures that more than one person is familiar with the changes being made, speeds up the review process, and leads to better feedback overall. Adding additional people when someone is unavailable has also been very helpful in getting the PRs to main faster. It is efficient work.
- Keeping track of your PR: PR owners have been doing a better job of following up on their open pull requests. This is important because an unattended PR blocks progress for everyone depending on that feature.
- Linking your issue to your PR: Connecting the relevant GitHub issue to its corresponding pull request has been done consistently. This keeps the project board accurate and makes it easy to trace what work is being done and why. This should continue without exception.

Start doing:

- Squash commits when you have more than 4: When a branch accumulates more than 4 commits, it should be squashed before merging into main. This keeps the commit history clean and readable for the whole team. A long list of small or redundant commits makes it harder to understand the history of changes and should be avoided going forward.

Stop doing:

- Not sending an update when you cannot attend a meeting: If you are unable to attend a meeting, it is your responsibility to send a written update to the team. Our meetings include standups, and missing one without any communication leaves the team without visibility into your progress. This is not acceptable and regardless of the reason for your absence, a quick message in Discord with your task status is the minimum expectation.

Do more of:

- Sending your update when you miss a meeting: This is related to the point above and worth reiterating. If you cannot attend, do not wait for someone to ask you. It should be your responsibility to share your update so the team can continue their standup without gaps.
- Keeping track of wiki and documentation tasks: Documentation has not been getting the same attention as development tasks. Wiki pages and documentation are part of the sprint workload and should be treated as such. Team members should be actively aware of what documentation tasks are assigned to them and ensure they are completed on time, just like any other task. -> For this, when we send a document in the Discord server, we request for all team members to react to the message, else the team lead will go check up with them in direct messages.

Do less of:

- Last minute wiki work: Documentation that is left to the last minute ends up being rushed, incomplete, or inaccurate. This has been an issue in previous sprints and needs to stop. Wiki and documentation tasks should be started early and updated progressively throughout the sprint, not all at once the night before a deadline. -> We intend to send more reminders for the team to do their tasks.


# Sprint 5 Summary

Goal: Focus on implementing everything that is related to the indoors mapping. Add the indoors POIs along with the general navigation.

For this sprint, because we all had a lot of deadlines and midterms to do, we decided to keep the workload light. The tasks for the sprint are displayed below, along with their status.

| Story ID | Title | Status | Estimate | Link |
| :---    | :---: |  :---: | :---:  |  ---: |
| US-3.5  |  Generate the Directions to my Next Event | Done | 21 | [US-3.5](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/20) |
| 151  |  Collect Floor Maps |   Done | 12 | [Issue 151](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/151) |
| US-5.1 | Locate rooms from both campuses (Loyola and SGW) | Done | 11 | [US-5.1](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/21) |
| US-5.2 | Generate the shortest path directions | Moved to Sprint 6 | 20 | [US-5.2](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/22) |
| US-5.4 | Highlight indoor points of interest | Moved to Sprint 6 | 8 | [US-5.4](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/24) |

### Challenges & Adjustments 

One of the main challenges in this sprint was balancing all of the work we had, especially when increased during midterm season where not only did we have to study, but also submit a lot of projects and assignments due. This is why the weight of the sprint is kept light. However, it seems that because our focus was elsewhere, the pace of the sprint went by extremely slow, and the improvement seen in the previous burndown chart could not be shown again with this sprint. This is why for the next sprint, we will finish the code early, along with any refactoring needed so the end of the sprint can be spent on documentation, and on the presentation.

### Burndown

<img width="695" height="349" alt="image" src="https://github.com/user-attachments/assets/ae64336d-6199-4bcf-83cd-13744271dec2" />

- Total Story Points: 48.0
- Completed Points (Sprint Velocity): 29.0
- Remaining Points: 19.0
- Progress: 60% by story points

### Retrospective 

Keep Doing

- Regular meetings & clarifications: Useful as they are used for check-ins which help prevent miscommunication and keep the team aligned on priorities. We will continue scheduling these meetings and encouraging open Q&A during sessions.

Start Doing

- Tracking the status of tasks which yours depends on: If a task before yours is blocked or delayed, it directly impacts progress. We need to lend each other more of a hand and also see if there is a possibility to start our task even earlier. 
- Bug reporting during development: Catching bugs at the time of writing code is easier and faster than finding them later in review or production. When working on a feature, we'll make it a habit to also scan for and make formal bug reports any bugs encountered along the way.

Stop Doing

- Skipping status updates when absent: When someone misses a meeting without updating their progress, the team is left without knowledge of your work, and we end up planning around incomplete information. If you can't attend, post a written update beforehand.
- Violating the 3 day rule for code: This is regarding the 3-day rule we set before, where new code should not be written in the last three days of a sprint. We'll treat the 3-day rule as a hard deadline, not a guideline.

Do More Of

- Detailed PR comments: Surface-level comments are not enough because we don't learn much from them, and we don't know if the review had been done properly. We will try to deepen the review comments, where we will try including things like time/space complexity of code.
- Proactively taking over delayed tasks: When a task is taking too long and blocking progress, waiting quietly, requesting progress or blaming the task assignee results in nothing and can cause a delay for the whole team. If a task before yours is taking too long, flag it and offer to take it over.
- Reaching out to struggling teammates: Issues left for last minute tend to snowball, affecting the whole team's velocity. We will make sure to check in with anyone who seems stuck or overwhelmed.

Do Less Of

- Last minute work: Rushing at the end leads to lower quality, less time for review, and added stress for everyone involved. We'll plan tasks earlier in the sprint to allow buffer time for proper review and iteration.

# Sprint 6 Summary

Goal: Refactoring all required code and finishing up what is left for indoor navigation if tasks have been moved from Sprint 5.

For this final sprint, we want to finalize the indoors feature along with all refactoring required.

| Story ID | Title | Status | Estimate | Link |
| :---    | :---: |  :---: | :---:  |  ---: |
| US-5.2 | Generate the shortest path directions | Ongoing | 20 | [US-5.2](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/22) |
| US-5.4 | Highlight indoor points of interest | Ongoing | 8 | [US-5.4](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/24) |
| US-5.3 | Display specialized directions for students with disabilities | Not Started | 13 | [US-5.3](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/23) |
| US-5.5 | Display directions between rooms in different floors | Not Started | 10 | [US-5.5](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/25) |
| US-5.6 | Display indoor directions between buildings on the same campus | Not Started | 10 | [US-5.6](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/26) |
| #250 | SonarQube Issues | Not Started | | [SonarQube Issues Link](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/250) |
| #176 | Refactoring Issues | Not Started | | [Refactoring Issues Link](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/176)

### Challenges & Adjustments 
During this sprint, one of the main challenges was maintaining consistent progress while working on more complex features and integrations. This sprint required more focus on implementation, debugging, and making sure everything worked properly together. Some tasks also took longer than expected because of unexpected technical issues, which slightly delayed progress at certain points in the sprint. Compared to the previous sprint, the team improved planning and task distribution by breaking down features into smaller, more manageable tasks. We also prioritized completing core functionalities earlier in the sprint to avoid last-minute pressure. As seen in the burndown chart, progress became more steady, and remaining work decreased toward the end. 

### Burndown

<img width="695" height="349" alt="image" src="https://github.com/user-attachments/assets/93ec47b0-f3db-408f-b514-e7910e2c6c6f" />

- Total Story Points: 78.0
- Completed Points (Sprint Velocity): 75.0
- Remaining Points: 3.0
- Progress: 96% by story points

### Retrospective 

This retrospective covers an overview of the entire project, discussing where our strengths lie and where we need to improve for future projects of similar or bigger scale.

Keep doing:
- Weekly Meetings: Throughout the project, we had 3 meetings (Sundays, Mondays & Wednesdays). These meetings were very helpful for keeping each other updated and discussing different issues we had. The number of meetings was good as it allowed us to keep track of everything that needed to be done. For future projects, meetings like this should be planned and attended on the regular.
- Coworking with others for better work: Coworking has really helped us work better together. Doing small calls or group sessions has proved to aid each other in finishing the tasks we had on our to-do lists. It was good that we did this for this project, but for future projects, we will keep note to attend these meetings more frequently.

Start doing:
- Prioritization of things: It feels like this project has had its prioritizations lying in the wrong components. We focused on parts that didn't matter as much as others. For future projects, we will try to keep in hand a list of most important tasks to finish, sorted by priorities. This would have been helpful in finishing important tasks first.

Do more of:
- Team communication and frequent updates: Updates had died down overall towards the end of the project. It was difficult to get updates from teammates who weren't attending. It would be amazing to do more communication and keep it consistent, and it will be an improvement we will all be keeping in mind for future projects, may it be regarding meetings or blockages in projects.

Stop doing:
- Last minute work (use to do lists, calendars): We all struggled overall with last minute work. This is something that can be easily fixed with to-do lists, frequent calendar usage or coworking. We have all made it a goal to improve our workflow to avoid last minute work for future projects, especially for the upcoming capstone project.



