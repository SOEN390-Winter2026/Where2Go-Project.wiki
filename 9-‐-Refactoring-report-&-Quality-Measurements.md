# Sprint 1
N/A
# Sprint 2
N/A
# Sprint 3

### SonarQube

Throughout the entirety of Sprint 3, SonarQube has been consistently running with every PR and commit to main branch and release1 branch, in which release1 is a release-specific branch we used to gather all of our code to one branch before committing to main. However, because having SonarQube on that other branch required paid subscription and because the free trial was ending, we stopped using release branched.

<img width="808" height="378" alt="image" src="https://github.com/user-attachments/assets/138d4646-c945-40b9-871b-3b1d4ceffb87" />

Now we can start with the metrics reported by SonarQube. Overall, the code is stable and shows no detected runtime defects, meaning it is unlikely to crash or misbehave. The software engineering practices are being well put into place, and besides the minor code smells, our repository is in a good state. Even the complexities are in a good state, which is very important. There's a low overall complexity, with a cyclomatic complexity of 220 and cognitive complexity of 116 distributed across 93 functions. Such values suggest that the codebase is easy to understand, test, and maintain, with little risk of logic errors caused by too complex control flow.

<img width="713" height="308" alt="image" src="https://github.com/user-attachments/assets/e17f4a77-bdba-4f8e-be55-19431a4e16b2" />

For code smells, we can see that most are low priority, regarding minor fixes that avoid possible future bugs. In the image below, we see that most are regarding zero fraction. In the backend folder, we have two medium level code smells that would improve maintainability if addressed.

<img width="905" height="430" alt="image" src="https://github.com/user-attachments/assets/86072366-99e6-4373-b98a-7fb2ef9ec8ce" />

Below is the overall conclusion of the report.

<img width="664" height="329" alt="image" src="https://github.com/user-attachments/assets/091d5ac7-d24c-4c7c-870b-704f0c23c471" />

### Codecov

For all implementations of features in Sprint 3, unit tests are done and CodeCov has been constantly analyzing test cases for every pull request. Unit tests are implemented upon implementing each user story. Therefore, each code file has designated test files. As shown in the dashboard, we hit an overall coverage of 97.58%, which is a huge win for the team. If you look at the trend graph, there’s a massive spike around mid-February where we finally integrated all our test cases into the PR workflow. We made it a rule that every user story had to have a matching test file before merging, and the data shows we actually stuck to it.

<img width="808" height="500" alt="image" src="https://github.com/user-attachments/assets/0f7968c6-215d-49f2-b288-e88eb2c0ab30" />

Looking at the commit history, most of our recent hits like the "Calendar Page" and the UI updates are sitting at a perfect 100% coverage. There are a couple of spots, like the "Filtering and modals" task, that are slightly lower at 97.94%, but that’s still way above the threshold we set for the project. The "test-as-you-go" approach worked well here, as almost every single implementation in this sprint was analyzed and verified by Codecov immediately after the pull request was made.

<img width="808" height="500" alt="image" src="https://github.com/user-attachments/assets/872c08b3-c944-465d-bb9f-1255e27f5f69" />

The sunburst chart and the file breakdown at the bottom show that we’ve basically covered every line of logic in our core files. Most of our .js files are at 100%, which means we don't have any dead code or untested edge cases hanging around. There are a few files like index.js and main.js that are just under 100%, mostly due to one or two missed hits, but overall, the codebase is looking really solid heading into the next sprint. The file breakdown also shows the number of tracked, covered, partial and missing lines required to test. This allows us to estimate allocated time to make the unit tests based on the number of tracked lines for each file.

<img width="808" height="500" alt="image" src="https://github.com/user-attachments/assets/b736018f-1fcf-40af-9f02-81239d2bf9c7" />



# Sprint 4

### CodeCov

<img width="776" height="371" alt="image" src="https://github.com/user-attachments/assets/7654f540-08d7-4d95-b182-1819dc4d4e75" />

<img width="901" height="883" alt="image" src="https://github.com/user-attachments/assets/2d475b7b-50b7-4082-b721-e16d82859b95" />

<img width="764" height="897" alt="image" src="https://github.com/user-attachments/assets/bd530735-62d9-45ef-9474-d3a4c8eaccb1" />


|Refactoring Type|Commit|Reasons|
|------|----|-----|
|Extract Component| https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/1f7c69fc6a25b3032d53d9670492d855a726ff29#diff-aba4ea778fd26cdb6a910d348851858bbffa726734e86e19e090db141e47a6f6 | App.js class was bloated by the map rendering logic. Moved Map rendering logic to a separate Map.js class |
|Rename Variable | https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/0c50fe12dcf57d0624c522afd8d248f68eda145d | Sonarqube checks didn't pass because of a variable named "Map". Changed "Map" to "CampusMap" |
|Extract Method | https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/4c636041ecc463dc78fff963453d97e1578b7eef | parseEventLocation had high cognitive complexity (20 vs SonarQube limit 15). Logic was moved into three helpers: lookupBuildingByNameOrCode, lookupBuildingInChunks, and lookupBuildingByAddress. This simplifies the main function and makes each step clearer. |
| Extract Method | https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/747b34712a2099483ad06c0d680f83edf98cf69d | `CalendarPage.js` restore logic exceeded 4 levels of nesting. Extracted `getValidCalendarIds` and `fetchCalendarsIfPermitted` as module-level helpers to flatten the structure and satisfy the max-depth lint rule. |