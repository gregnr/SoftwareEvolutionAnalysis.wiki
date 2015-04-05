# Question
### Is it possible that a relation exists between the amount of work that goes into creating test cases and the number of bugs that a project experiences? How does this change over time?

#####Hypothesis#####
The amount of bugs a project has will decrease as the volume of unit tests increase.

#####Importance of this in Software Evolution#####
It could be of great interest to developers as understanding a relationship between test cases and issues would help to allocate the proper amount of resources to QA.

#Methodology
**Tools:**  
* Git   
* Github (issue tracking API)  
* Node.js    
* Plotly

**Steps:** 

1. Identify code bases that have a significant history of unit tests and provide issue tracking. We will be using Github for this.   
2. Develop a script that will, given a github repository and a path to the unit test folder, determine two data sets: Frequency of bugs and volume of unit tests over time. We will gather the frequency of bugs by recording the number of issues opened per unit time. We will gather the volume of unit tests by measuring the number of lines of code in all files within the test directory per unit time. The unit of time will be weekly.   
3. Graph the data and observe to see if there's any relation.

**Instructions to run/compile our [code](https://github.com/gregnr/SoftwareEvolutionAnalysis/tree/master/src):**  
On command line:

Install Node.js and its package manager NPM. See [these instructions](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager).   

Clone the repository:   
> git clone https://github.com/gregnr/SoftwareEvolutionAnalysis  

Navigate into the repository's directory. Run the command:   
> npm install   

This will download dependencies used by the program into a **node_modules** directory.   

Run the program by entering:   
> node src/main.js   

Follow the prompts on screen.

On internet browser:   
Navigate to http://24.108.151.71:3000/   
 
**Data sources used in our experiment:**    
 

**List of metrics used in our experiment:**

# Results:  
  
# Analysis:  
> answer to to your original question based on these data sources and your methodology

**Threats to validity:**  

**Future work:** 

#Project Management Information
### Milestones and timelines: 
  
### [Sprint 1](https://github.com/gregnr/SoftwareEvolutionAnalysis/milestones/Sprint%201) (March 11 - March 18, 2015)
- [Integrate bootstrap and stand up the static UI](https://github.com/gregnr/SoftwareEvolutionAnalysis/issues/31)
- [Formalize API and document](https://github.com/gregnr/SoftwareEvolutionAnalysis/issues/30)
- [Filter Issues by labels, keywords and whether they are pull request](https://github.com/gregnr/SoftwareEvolutionAnalysis/issues/29)
- [Allow Filtering Test File Types by Regex Expression](https://github.com/gregnr/SoftwareEvolutionAnalysis/issues/20)

### [Sprint 2](https://github.com/gregnr/SoftwareEvolutionAnalysis/milestones/Sprint%202) (March 18 - March 25, 2015)
- [Hookup server side API to our tool](https://github.com/gregnr/SoftwareEvolutionAnalysis/issues/33)
- [Get client side JS requests working to hookup API to static UI](https://github.com/gregnr/SoftwareEvolutionAnalysis/issues/32)

### [Sprint 3](https://github.com/gregnr/SoftwareEvolutionAnalysis/milestones/Sprint%203) (March 25 - April 1, 2015)
- [UI artifacts for integrating with the Labels API](https://github.com/gregnr/SoftwareEvolutionAnalysis/issues/35)
- [Add API for displaying list of project labels](https://github.com/gregnr/SoftwareEvolutionAnalysis/issues/34)

### [Sprint 4](https://github.com/gregnr/SoftwareEvolutionAnalysis/milestones/Sprint%204) (April 1 - April 8, 2015)
- [Integration tasks, testing and verification (polishing of software)](https://github.com/gregnr/SoftwareEvolutionAnalysis/issues/36)

### [Project Finalization](https://github.com/gregnr/SoftwareEvolutionAnalysis/milestones/Project%20Finalization) (By April 21, 2015)
- [Deploy project to server for public access  (future)](https://github.com/gregnr/SoftwareEvolutionAnalysis/issues/38)
- [Analyse graphs, prepare presentation/report](https://github.com/gregnr/SoftwareEvolutionAnalysis/issues/37)


*For current status of the following items, you can check the [Issues page](https://github.com/gregnr/SoftwareEvolutionAnalysis/milestones) of the project, which includes up to date information on who is assigned and state of work.*

### Roles of team members:  




