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

# Sprint 4

|Refactoring Type|Commit|Reasons|
|------|----|-----|
|Extract Component| https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/1f7c69fc6a25b3032d53d9670492d855a726ff29#diff-aba4ea778fd26cdb6a910d348851858bbffa726734e86e19e090db141e47a6f6 | App.js class was bloated by the map rendering logic. Moved Map rendering logic to a separate Map.js class |
|Rename Variable | https://github.com/SOEN390-Winter2026/Where2Go-Project/commit/0c50fe12dcf57d0624c522afd8d248f68eda145d | Sonarqube checks didn't pass because of a variable named "Map". Changed "Map" to "CampusMap"