We created a [spreadsheet and graphs](https://github.com/gregnr/SoftwareEvolutionAnalysis/blob/master/Results.xlsx) to analyse and observe the relation between frequency of bugs and volume of unit tests over time. Each repository's results are in their own sheet (tab).

We found that there does seem to be a relation between unit tests and bugs produced, but in a different way than we originally thought. Observing unit test changes over time (derivative) seems to more accurately predict the quantity of bugs in the future. For example, around **week 2335** in the **angular.js** results, we see a significant spike in unit tests followed by a significant decrease in issues in the remaining weeks. This relation is not as obvious if you just observe the raw unit test volume over time.

**Threats to validity:**   

- How well do lines of code represent unit test volume? There may be better ways to represent this volume - for example, would a ratio of unit test LOC to total project LOC be more accurate? We would like to answer these types of questions in future work.
- GitHub bugs being added arbitrarily. Some projects, especially new ones, tend to have sporatic commits, bug reports, etc. Without a consistent development cycle involving QA and build automation, it may be hard to make a relationship between unit tests and bug reports. Because of this, some data sources simply will not show any relation. More mature projects however, do seem to produce a relationship. Angular.js for example, clearly shows a decrease in issues after adding unit tests in **week 2335**, but this only became clear after many years of development.

**Future work:** 
- Gather more data by running our tool on more repositories
- Automate calculating unit test changes over time (derivative)
- Complete project [issues](https://github.com/gregnr/SoftwareEvolutionAnalysis/issues) which make to tool more flexible for a greater range of projects. For example, let the user [filter test file types with a regex expression](https://github.com/gregnr/SoftwareEvolutionAnalysis/issues/20).
- Bug Fixes
- Add automatic Visualization/graphs