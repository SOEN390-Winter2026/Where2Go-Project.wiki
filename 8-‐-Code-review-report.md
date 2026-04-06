# Release 1

| # | Pull Request | Author | Reviewer(s) |
|---|--------------|--------|-------------|
| 1 | [#66 – Building Markers & Callout Component](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/66) | MugishaSamy | Adriana643, Steven01231 |
| 2 | [#118 – Implementation of CodeCov and Addition of OutdoorDirection Page](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/118) | Steven01231 | Adriana643, xidxnx |
| 3 | [#122 – Store Selected Route and Update UI](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/122) | xidxnx | Adriana643, Steven01231 |


### [#66 – Building Markers & Callout Component](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/66)

**Issues discussed:**
- Building callout popups were not rendering on Android (only on iOS). The root cause was that `tracksViewChanges` was set to `false` in `BuildingCallout.js`, which prevented the markers from re-rendering and displaying the popup on Android.
- The initial callout implementation was platform-specific.
- Failing unit tests that needed to be resolved before the PR could be merged.

**Resolution:**
- Change of `tracksViewChanges` to `true` in `BuildingCallout.js`.
- The callout popup was replaced with a slide-up modal component that works correctly on both platforms.
- Unit tests were fixed and additional tests were added for the modal component.
- SonarQube provided a positive report.

### [#118 – Implementation of CodeCov and Addition of OutdoorDirection Page](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/118)

**Issues discussed:**
- The entire `coverage/` folder was being committed to the repository. Coverage reports are user-specific (containing local machine paths) and serve no purpose in a shared repo, causing unnecessary clutter.
- `.gitignore` entry was written as `coverage/` rather than `/coverage`, which would not correctly prevent the folder from being pushed. This was caught through live testing.
- `console.log("wow")` left inside `OutdoorDirection.js`, which is a bad practice in production code.

**Resolution:**
- The `coverage/` folder was deleted from the repository and `/coverage` was correctly added to both the frontend and backend `.gitignore` files.
- The placeholder `console.log` was removed from `OutdoorDirection.js`.
- Test cases were added for the `OutdoorDirection` page which resolved the initial SonarQube failure.
- SonarQube passed with 100% coverage on new code and 0 security hotspots.

### [#122 – Store Selected Route and Update UI](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/122)

**Issues discussed:**
- `node_modules` folder had been committed at the root level of the repository, outside both the frontend and backend directories.
- `RightMenuBar.js` had insufficient test coverage (based on CodeCov report).
- A `.env` file was also found committed in the branch, which posed a potential security concern.
- General process reminder that tests should be written prior to submitting a PR, not added reactively during review.

**Resolution:**
- The `node_modules` folder was removed from the repository.
- The `.env` file was removed from the branch.
- Additional test cases covering the From/To input fields and the Filter Button in the `OutdoorDirection` page.
- Unused imports were cleaned up.
- SonarQube passed with 100% coverage on new code and 0 new issues before merging.

# Release 2

| # | Pull Request | Author | Reviewer(s) |
|---|--------------|--------|-------------|
| 1 | [#150 – POIs Filtering and Modals](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/150) | Adriana643 | Steven01231, ibti-m |
| 2 | [#149 – Fetch and Normalize Transport Options & Display Concordia Shuttle](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/149) | xJennaS | Jammie-A, xidxnx |
| 3 | [#191 – POIs Toggle and POIs Appearing on Map](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/191) | Adriana643 | oceven, xidxnx |
| 4 | [#180 – E2E Maestro Tests for US 2.3.5 and 2.4.5](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/180) | xJennaS | Jammie-A, Adriana643 |
| 5 | [#211 – Generate Route Options to the Next Event](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/211) | ibti-m | Adriana643, oceven |

### [#150 – POIs Filtering and Modals](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/150)

**Issues discussed:**
- A bug was identified where POI markers were being regenerated continuously while moving the slider, causing visual glitches. The `useEffect` in `PoiSlider.js` was triggering a fetch every time `sliderRadius` changed.
- A reviewer suggested making the building name label clickable as an additional way to change buildings, which was discussed and then deemed redundant because there were already an existing map interaction and a load button.
- Missing required dependency (`@react-native-community/slider`) was not documented in the PR description.

**Resolution:**
- The slider was refactored to only trigger a fetch on press of a dedicated load button (`Pressable`), decoupling the API call from the slider's value change event.
- The clickable label suggestion was rejected as it would create redundancy with existing UI interactions.

### [#149 – Fetch and Normalize Transport Options & Display Concordia Shuttle](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/149)

**Issues discussed:**
- The CI pipeline was failing.
- A reviewer flagged that the directions API only returned the first route per transport mode, while the Google Directions API supports multiple alternative routes.
- A regex vulnerability was detected and flagged for removal.

**Resolution:**
- The CI failure was fixed and a deduplication patch was applied.
- It was agreed to keep one route per mode for this PR's scope, with a TODO comment added for future alternative route support, to be addressed in a follow-up PR.
- The regex vulnerability was removed. SonarQube passed with 89% coverage on new code.

### [#191 – POIs Toggle and POIs Appearing on Map](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/191)

**Issues discussed:**
- POI markers were not visible on Android despite data being received correctly. The root cause was identified as using child components inside `<Marker>` in React Native Maps, which does not render properly on Android.
- A separate issue was reported where pressing the load button triggered an API error on emulator.

**Resolution:**
- The `<Marker>` component was refactored to use a flat rendering approach compatible with both iOS and Android. A bug report ([#193](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/193)) was created and linked.
- The API key issue was confirmed to be a local setup problem, not a code defect.

### [#180 – E2E Maestro Tests for US 2.3.5 and 2.4.5](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/180)

**Issues discussed:**
- The first Maestro test unexpectedly triggered the Android emulator's stylus input dialog when selecting a text field, requiring manual dismissal to continue the test flow.

**Resolution:**
- The stylus dialog issue was confirmed to be an emulator-specific quirk that only occurs once after a full data wipe or restart, not a defect in the test itself. Other reviewers confirmed tests ran cleanly on their setups.

### [#211 – Generate Route Options to the Next Event](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/211)

**Issues discussed:**
- The user story referenced generating mixed indoor/outdoor navigation, but the PR only implements outdoor routing. This led to a discussion on whether indoor navigation was expected in the current sprint.
- A bug was found where certain building names (e.g., "Henry F. Hall") failed to match because `BUILDING_NAME_TO_CODE` in `eventLocationParser.js` only contained exact string keys with no alias or substring fallback.
- A reviewer noted that `CalendarPage.js` was becoming bloated and hard to maintain.

**Resolution:**
- It was confirmed that indoor navigation is planned for a later sprint, making the user story description imprecise rather than a missing implementation.
- The parsing limitation was acknowledged: the issue only arises when events are added manually with non-standard names; the Chrome extension populates names that match the parser's conventions. A refactor of the parser is deferred.
- A refactor of `CalendarPage.js` was flagged as future technical debt. SonarQube passed with 94% coverage on new code.

# Release 3

| # | Pull Request | Author | Reviewer(s) |
|---|--------------|--------|-------------|
| 1 | [#259 Visualize Indoor Maps and Switch Between Floors](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/259) | Adriana643 | afkCYa, xJennaS |
| 2 | [#261 Define accessible route](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/261) | oceven | Adriana643, Jammie-A, xJennaS |
| 3 | [#266 Connect JSON to indoor maps & identify indoor building exits](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/266) | Adriana643 | Ellakaliza, ibti-m |
| 4 | [#267 Implement manually add event button](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/267) | afkCYa | Adriana643, Jammie-A |
| 5 | [#271 Generate combined building-to-building route](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/271/) | ibti-m | Adriana643, afkCYa |
| 6 | [#280 Display Accessibility routes](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/280) | Jammie-A | oceven, xidxnx |


### [#259 Visualize Indoor Maps and Switch Between Floors](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/259)
Issues discussed:
- PNG vs png extension issues
- Floor selection has high time complexity from repeatedly reloading data every render
- Styles bloat the page

Resolution:
- Renamed the images extension
- Added useMemo to lower rendering to only happen when data changes
- Created a refactoring task for all the styles [#260](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/260)

### [#261 Define accessible route](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/261)
Issues discussed:
- Sorting routes nodes time complexity is O(nlogn)
- Mocks repeat a lot with minor changes
- Unclear error messages

Resolution:
- Replaced sorting with min heap (time complexity of O(logn)
- Improvement in the search function into a direct lookup
- Mocks refactored into another file
- Added more paths to hit different errors

### [#266 Connect JSON to indoor maps & identify indoor building exits](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/266)
Issues discussed:
- Confusion over similar naming of function and what code does
- Potential fetching error are uncaught

Resolution:
- Moved the function into utils and combined functions with conditional statements to trigger different behaviours
- Added check for malformatted data by throwing HTTP error codes

### [#267 Implement manually add event button](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/267)
**Issues discussed:**
- Input entering issues for time
- Keyboard covers interactable content (dropdown list)
- Input formatting issue for date

**Resolution:**
- Function to autoformat time
- Made the dropdown be pushed up when keyboard is active

### [#271 Generate combined building-to-building route](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/271/)
**Issues discussed:**
- Confusion about what the PR is about
- Unused folder was updated
- Sonarqube issue (high cognitive complexity)
- Repeated code mock/code patterns

**Resolution:**
- PR description updated/changed
- Deleted unused folder code
- Created resolving sonarqube issue [#286](https://github.com/SOEN390-Winter2026/Where2Go-Project/issues/286)
- Refactored the mocks & patterns into reusable component

### [#280 Display Accessibility routes](https://github.com/SOEN390-Winter2026/Where2Go-Project/pull/280)
**Issues discussed:**
- Readability issue for conditionals
- Sonarqube issue (extract component for maintanability)

**Resolution:**
- Created smaller helper functions to make logic clearer
- Sonarqube issue addressed