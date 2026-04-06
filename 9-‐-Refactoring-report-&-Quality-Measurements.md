# Sprint 1
SonarQube and CodeCov had not been set up at this point. This sprint was about documentation, and basic repo set up, so there was no refactoring involved.

| Refactoring Type | Commit | Reasons |
|---|---|---|
| N/A | N/A | N/A |
# Sprint 2
SonarQube and CodeCov had been set up at the end of the sprint. Thus, no data had been collected. There was also no refactoring done due to tasks being accomplished extremely late and being moved to the next sprint.

| Refactoring Type | Commit | Reasons |
|---|---|---|
| N/A | N/A | N/A |
# Sprint 3
## Refactoring

| Refactoring Type | Commit | Reasons |
|---|---|---|
| Refactor Slider to fetch with Pressable | [GitHubCommitLink](https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/92c3fd11ab8d43ba529161930cf17dcca57639f8) | The slider for POIs was struggling to properly fetch them, sometimes fetching while sliding instead of when it comes to a stop. A button has been added to have better control of the POIs loading. |


## Quality Measurements

### SonarQube

Throughout the entirety of Sprint 3, SonarQube has been consistently running with every PR and commit to main branch and release1 branch, in which release1 is a release-specific branch we used to gather all of our code to one branch before committing to main. However, because having SonarQube on that other branch required paid subscription and because the free trial was ending, we stopped using release branched.

<img width="808" height="378" alt="image" src="https://github.com/user-attachments/assets/138d4646-c945-40b9-871b-3b1d4ceffb87" />

Now we can start with the metrics reported by SonarQube. Overall, the code is stable and shows no detected runtime defects, meaning it is unlikely to crash or misbehave. The software engineering practices are being well put into place, and besides the minor code smells, our repository is in a good state. Even the complexities are in a good state, which is very important. There's a low overall complexity, with a cyclomatic complexity of 220 and cognitive complexity of 116 distributed across 93 functions. Such values suggest that the codebase is easy to understand, test, and maintain, with little risk of logic errors caused by too complex control flow.

<img width="713" height="308" alt="image" src="https://github.com/user-attachments/assets/e17f4a77-bdba-4f8e-be55-19431a4e16b2" />

For code smells, we can see that most are low priority, regarding minor fixes that avoid possible future bugs. In the image below, we see that most are regarding zero fraction. In the backend folder, we have two medium level code smells that would improve maintainability if addressed.

<img width="905" height="430" alt="image" src="https://github.com/user-attachments/assets/86072366-99e6-4373-b98a-7fb2ef9ec8ce" />

Below is the overall conclusion of the report.

<img width="664" height="329" alt="image" src="https://github.com/user-attachments/assets/091d5ac7-d24c-4c7c-870b-704f0c23c471" />

The following table summarizes the key metrics recorded at the end of Sprint 3, as reported by SonarQube:

| Metric | Value |
|---|---|
| Lines of Code | 2,554 |
| Total Lines | 2,859 |
| Files | 15 |
| Functions | 93 |
| Statements | 342 |
| Comment Lines | 163 |
| Documentation (Comments %) | 6.0% |
| Duplication Density | 0.0% |
| Duplicated Lines | 0 |
| Cyclomatic Complexity | 220 |
| Cognitive Complexity | 116 |
| Technical Debt | 2h 7min (0.2% ratio) |
| Security Vulnerabilities | 0 |
| Security Hotspots | 1 |
| Bugs | 0 |
| Code Smells (Convention Violations) | 55 (4 Medium, 52 Low) |
| Reliability Rating | A |
| Security Rating | A |
| Maintainability Rating | A |

### Addressing Technical Debt, Code Convention Violations & Security Vulnerabilities

#### Technical Debt & Code Violation
| PR / Commit | Description |
|---|---|
| [GithubLink](https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/cf7ade94db908b925bc0332e959ef76e877e38c5) | Props Validation to SideLeftBar.js |
| [GithubLink](https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/aa2e3ec439e149a794624017d8be822108e9d3ef) | Removing Dead Code in App.js |
| [GithubLink](https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/30789db70710ba4628022819860a76b2838bed2e) | Remove Duplicate Code in OutdoorDirection.js |
| [GithubLink](https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/36e5f5743f22005960b4bedba069daf2d2d8e8e0) | Props Validation to Login.js |
| [GithubLink](https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/6813cab136726d9ce1aa4baeb7b5ca5412a2b8d8) | Remove Unused Imports from OutdoorDirection.js |

#### Security Vulnerabilities
| PR / Commit | Description |
|---|---|
| [GithubLink](https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/22edc11b119eaa034110066995ec9a1b06175f36) | Remove Regex Vulnerability in OutdoorDirection.js |
| [GithubLink](https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/c337daa9c550528302686e8de471c675ed1dce80) | Remove .env (API key) that was accidentally committed previously |

### Codecov

For all implementations of features in Sprint 3, unit tests are done and CodeCov has been constantly analyzing test cases for every pull request. Unit tests are implemented upon implementing each user story. Therefore, each code file has designated test files. As shown in the dashboard, we hit an overall coverage of 97.58%, which is a huge win for the team. If you look at the trend graph, there’s a massive spike around mid-February where we finally integrated all our test cases into the PR workflow. We made it a rule that every user story had to have a matching test file before merging, and the data shows we actually stuck to it.

<img width="808" height="500" alt="image" src="https://github.com/user-attachments/assets/0f7968c6-215d-49f2-b288-e88eb2c0ab30" />

Looking at the commit history, most of our recent hits like the "Calendar Page" and the UI updates are sitting at a perfect 100% coverage. There are a couple of spots, like the "Filtering and modals" task, that are slightly lower at 97.94%, but that’s still way above the threshold we set for the project. The "test-as-you-go" approach worked well here, as almost every single implementation in this sprint was analyzed and verified by Codecov immediately after the pull request was made.

<img width="808" height="500" alt="image" src="https://github.com/user-attachments/assets/872c08b3-c944-465d-bb9f-1255e27f5f69" />

The sunburst chart and the file breakdown at the bottom show that we’ve basically covered every line of logic in our core files. Most of our .js files are at 100%, which means we don't have any dead code or untested edge cases hanging around. There are a few files like index.js and main.js that are just under 100%, mostly due to one or two missed hits, but overall, the codebase is looking really solid heading into the next sprint. The file breakdown also shows the number of tracked, covered, partial and missing lines required to test. This allows us to estimate allocated time to make the unit tests based on the number of tracked lines for each file.

<img width="808" height="500" alt="image" src="https://github.com/user-attachments/assets/b736018f-1fcf-40af-9f02-81239d2bf9c7" />



# Sprint 4

## Refactoring
|Refactoring Type|Commit|Reasons|
|------|----|-----|
|Extract Component| https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/1f7c69fc6a25b3032d53d9670492d855a726ff29#diff-aba4ea778fd26cdb6a910d348851858bbffa726734e86e19e090db141e47a6f6 | App.js class was bloated by the map rendering logic. Moved Map rendering logic to a separate Map.js class |
|Rename Variable | https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/0c50fe12dcf57d0624c522afd8d248f68eda145d | Sonarqube checks didn't pass because of a variable named "Map". Changed "Map" to "CampusMap" |
|Extract Method | https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/4c636041ecc463dc78fff963453d97e1578b7eef | parseEventLocation had high cognitive complexity (20 vs SonarQube limit 15). Logic was moved into three helpers: lookupBuildingByNameOrCode, lookupBuildingInChunks, and lookupBuildingByAddress. This simplifies the main function and makes each step clearer. |
| Extract Method | https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/747b34712a2099483ad06c0d680f83edf98cf69d | `CalendarPage.js` restore logic exceeded 4 levels of nesting. Extracted `getValidCalendarIds` and `fetchCalendarsIfPermitted` as module-level helpers to flatten the structure and satisfy the max-depth lint rule. |

## Quality Measurements

### SonarQube

The codebase grew by a lot in Sprint 4, more than doubling in lines of code (from 2,554 to 5,528) and files (from 15 to 37), reflecting the significant feature work completed during this release. Security and reliability remain strong, with 0 vulnerabilities, 0 bugs, and an A rating across both categories. One unreviewed security hotspot exists in the overall codebase, which will be addressed in a future sprint.
Complexity has scaled proportionally with the codebase size, where the cyclomatic complexity increased from 220 to 714 and cognitive complexity from 116 to 373. Technical debt rose from 2h 7min to 6h 8min, driven by an increase in code smells (55 to 82), most of which are convention-level issues. This is because the features we added were more advanced than previous ones, and with more code arrives more code smells despite having addressed previous ones. Maintainability remains rated A with zero effort needed to maintain that rating, and duplication stays at 0.0% throughout.
Test coverage dipped slightly from 97.58% to 94.6%, still a good result given the significant volume of new code added. The comment ratio also decreased (6.0% to 3.5%), which is worth keeping an eye on as the codebase continues to grow.

<img width="635" height="349" alt="image" src="https://github.com/user-attachments/assets/ec8d151e-753a-4a77-a084-c96645528b0d" />

<img width="663" height="443" alt="image" src="https://github.com/user-attachments/assets/8fdc70ea-a1cd-4b3a-9ff6-79482c304ad9" />

<img width="542" height="321" alt="image" src="https://github.com/user-attachments/assets/46dc02bc-b025-4d1a-81c6-381725cf151b" />


| Metric | Value |
|---|---|
| Lines of Code | 5,528 |
| Total Lines | 6,093 |
| Files | 37 |
| Functions | 278 |
| Statements | 979 |
| Comment Lines | 199 |
| Documentation (Comments %) | 3.5% |
| Duplication Density | 0.0% |
| Duplicated Lines | 0 |
| Cyclomatic Complexity | 714 |
| Cognitive Complexity | 373 |
| Technical Debt | 6h 8min |
| Security Vulnerabilities | 0 |
| Security Hotspots | 1 |
| Bugs | 0 |
| Code Smells (Convention Violations) | 82 |
| Reliability Rating | A |
| Security Rating | A |
| Maintainability Rating | A |

### CodeCov

Throughout Release 2, a lot of features have been implemented, which increased the number of unit tests to be done for each feature. From 73 tests in Release 1 to 373 tests in Release 2, this indicates that there were a lot of work done in the project. In additional, the coverage percentage has stayed close to a 100%, meaning that as features are being implemented, unit tests are also generated to verify each function to work.

<img width="776" height="371" alt="image" src="https://github.com/user-attachments/assets/7654f540-08d7-4d95-b182-1819dc4d4e75" />

<img width="901" height="883" alt="image" src="https://github.com/user-attachments/assets/2d475b7b-50b7-4082-b721-e16d82859b95" />

<img width="764" height="897" alt="image" src="https://github.com/user-attachments/assets/bd530735-62d9-45ef-9474-d3a4c8eaccb1" />

# Sprint 5
## Refactoring
|Refactoring Type|Commit|Reasons|
|------|----|-----|
|Extract Component and Methods| https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/241 | OutdoorDirections.js class had some repeating component for building autocomplete as well as access to data file for that specific task. Refactored to locationSearch (methods) and AutocompleteDropdown (component) |
|Extract Function| https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/1a9b679993841ca95b5af35aaa4c47a02b8e8bf9| In IndoorMaps.test.js, every test inside the directions tab group was repeating the same two setup lines — render(<IndoorMaps {...defaultProps} />) and fireEvent.press(getByText('Get Room Directions')) — at the top of each it() block. These two lines were extracted into a beforeEach() inside a new describe('directions tab', ...) block, so the setup runs once before each test automatically. Each it() now only contains its unique expect() assertion.|
|Extract function | https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/cbb4fd55c023d80588f3b578544e8e952213b9f2|In IndoorMapsBottomSheet.js, two duplications were removed. The repeated label+value text pattern for Building, Code, and Address was extracted into an InfoRow component. The near-identical "From" and "To" dropdown blocks (~30 lines each) were extracted into a reusable LocationSelector component, with shared handler logic moved into makeLocationHandlers.|
### SonarQube

Sprint 5 shows continued increase of code in the codebase, with lines of code increasing from 5,528 to 6,348 and files going from 37 to 43, reflecting ongoing feature development. Code quality remains good, with zero bugs and security vulnerabilities, along with no code duplication. Code smells actually decreased slightly from 82 to 80, which is a small but positive sign. It will keep improving in the next and final sprint. Technical debt grew modestly from 6h 8min to 6h 42min, which is expected given the amount of new code added. Complexity also increased (cyclomatic: 714 increased to 795, cognitive: 373 increased to 417), which is normal because of the growth of our codebase. Test coverage lowered slightly from 94.6% to 93.9%, which makes sense with the code increase along with a lowered threshold for required coverage from Codecov. Overall, the project maintains an A rating across reliability, security, and maintainability, indicating a healthy and well-managed codebase.

<img width="756" height="158" alt="image" src="https://github.com/user-attachments/assets/bd1cdfb9-9e1d-4d11-804c-9d2a36738426" />

<img width="766" height="290" alt="image" src="https://github.com/user-attachments/assets/8f9f913e-2099-4849-a20b-c5a2213c9997" />

<img width="766" height="293" alt="image" src="https://github.com/user-attachments/assets/835851da-5881-4c59-a9db-311a3ed80489" />

<img width="677" height="391" alt="image" src="https://github.com/user-attachments/assets/b2e870b3-6b10-4c71-87e3-3775d58837d7" />

<img width="591" height="356" alt="image" src="https://github.com/user-attachments/assets/1e39b7c1-adb7-4f11-a56c-95180fb5aa0b" />

| Metric | Value |
|---|---|
| Lines of Code | 6,348 |
| Total Lines | 7,027 |
| Files | 43 |
| Functions | 315 |
| Statements | 1,096 |
| Comment Lines | 251 |
| Documentation (Comments %) | 3.8% |
| Duplication Density | 0.0% |
| Duplicated Lines | 0 |
| Cyclomatic Complexity | 795 |
| Cognitive Complexity | 417 |
| Technical Debt | 6h 42min |
| Security Vulnerabilities | 0 |
| Security Hotspots | 0 |
| Bugs | 0 |
| Code Smells (Convention Violations) | 80 |
| Reliability Rating | A |
| Security Rating | A |
| Maintainability Rating | A |

### CodeCov

<img width="1651" height="547" alt="image" src="https://github.com/user-attachments/assets/c0040192-e450-4166-90c2-d2a3491daa95" />

<img width="1030" height="982" alt="image" src="https://github.com/user-attachments/assets/fbb84b82-ce07-4e21-91c6-3239d3f94672" />

<img width="1542" height="414" alt="image" src="https://github.com/user-attachments/assets/07923135-5e68-41e9-bfbd-8985509ff4ea" />


As reported by Codecov, the overall test coverage remains high, indicating that the unit tests exercise a large portion of the codebase. However, such a high coverage percentage may not accurately reflect real-world testing practices, as achieving near-complete coverage often requires testing trivial or low-risk code paths.

Therefore, the team has decided to adjust the required coverage threshold to 80%, which is more realistic and aligns better with industry standards. This threshold ensures that:

* Critical functionality is thoroughly tested
* Edge cases are reasonably covered
* Development efforts remain focused on meaningful tests rather than artificially inflating coverage


# Sprint 6
## Refactoring
|Refactoring Type|Commit|Reasons|
|------|----|-----|
|Removed unused imports| https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/fa57f1071628a0ae4445dd56392677da92beb2d2 | There were may unused import across different files that lowered our code quality |
|Method Extractions| https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/a5c6950adc8e8977b801c4d7eca26a91c0009ddc | in indoorAccessibleRouting.js the function buildMultiFloorGraph had too many responsibilities so we extracted helper functions : indexFloorWaypoints, buildFloorGraphsAndAliases, linkAllFloorWaypoints |
|Extract Function| https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/a117d48cb53b2aa1ebafe8c8a3499e2c7b5d2f6c#diff-fed5d6ef583a901a200c15639c0db3e6d98ebf763bfc133911793de8f428fc9fR1-R82 |Inside the test file, each test case had its own inline jest.resetModules() + jest.doMock("../indoorData", ...) + require(...) block repeated. This setup logic was extracted into three reusable functions: loadGenerateAccessibleIndoorPath(indoorMaps) (handles module reset and mock registration), defaultIndoorMaps() (returns the standard two-floor SGW/H building fixture), and makeFloor(floorKey, { waypoints, rooms }) (builds a single floor data object). These three functions were then moved to a dedicated __mocks__ file so any test file can import them instead of repeating the setup inline. |
|Extract Component |https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/281/changes/0e59e87edda790ec4caed319c602158ae1c428cf| IndoorSideLeftBar.js and SideLeftBar.js duplicated shared structure, state, and JSX. Extracted SideLeftBarBase as a shared base using the Template pattern. The template contains all the parts the side bars share in common|

### SonarQube

<img width="571" height="337" alt="image" src="https://github.com/user-attachments/assets/37ece5e3-c5fb-47fd-b68f-3c6ac142f19e" />

<img width="749" height="427" alt="image" src="https://github.com/user-attachments/assets/0ea6c1fa-b393-41c6-84cb-31eea082c896" />

<img width="389" height="281" alt="image" src="https://github.com/user-attachments/assets/76a249fa-5cbf-418e-bf88-e6693d402f57" />


### CodeCov

<img width="1528" height="500" alt="image" src="https://github.com/user-attachments/assets/5dbe4d45-5e9c-4f86-b03a-98b9320d2583" />


# Metrics Evolution Chart

The table below tracks the evolution of key SonarQube metrics across all sprints. Sprints 1 and 2 had no data as the tools were not yet configured.

| Metric | Sprint 1 | Sprint 2 | Sprint 3 | Sprint 4 | Sprint 5 | Sprint 6 |
|---|---|---|---|---|---|---|
| Lines of Code | N/A | N/A | 2,554 | 5,528 | 6,348 | 10,776 |
| Files | N/A | N/A | 15 | 37 | 43 | 65 |
| Documentation (Comments %) | N/A | N/A | 6.0% | 3.5% | 3.8% | 3.5% |
| Duplication Density | N/A | N/A | 0.0% | 0.0% | 0.0% | 0.4% |
| Cyclomatic Complexity | N/A | N/A | 220 | 714 | 795 | 1,969 |
| Cognitive Complexity | N/A | N/A | 116 | 373 | 417 | 1,151 |
| Technical Debt | N/A | N/A | 2h 7min | 6h 8min | 6h 42min | 0 |
| Security Vulnerabilities | N/A | N/A | 0 | 0 | 0 | 0 |
| Code Smells | N/A | N/A | 55 | 82 | 80 | 0 |
| Bugs | N/A | N/A | 0 | 0 | 0 | 0 |
| Test Coverage (Codecov) | N/A | N/A | 97.58% | 94.6% | 93.9% | 95.0% |

