We created a [spreadsheet and graphs](https://github.com/gregnr/SoftwareEvolutionAnalysis/blob/master/Results.xlsx) to analyse and observe the relation between frequency of bugs and volume of unit tests over time. Each repository's results are in their own sheet (tab).

We found that unit test changes over time (derivative) can often more accurately predict the quantity of bugs in the project. For example, around **week 2335** in the **angular.js** results, we see a significant spike in unit tests followed by a significant decrease in issues in the remaining weeks.

**Threats to validity:**   
How well do lines of code represent unit test volume? There may be better ways to represent this volume - for example, would a ratio of unit test LOC to total project LOC be more accurate? We would like to answer these types of questions in future work.

**Future work:** 
- Gather more data by running our tool on more repositories
- Automate calculating unit test changes over time (derivative)
- Complete project [issues](https://github.com/gregnr/SoftwareEvolutionAnalysis/issues) which make to tool more flexible for a greater range of projects. For example, let the user [filter test file types with a regex expression](https://github.com/gregnr/SoftwareEvolutionAnalysis/issues/20).
- Bug Fixes
- Add automatic Visualization/graphs