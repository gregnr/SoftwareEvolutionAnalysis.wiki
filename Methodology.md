**Tools:**  
* Git   
* Github (issue tracking API)  
* JavaScript running under Node.js    

**Steps:** 

1.Identify code bases that have a significant history of unit tests and provide issue tracking. We will be using Github for this.   
2.Develop a script that will, given a github repository and a path to the unit test folder, determine two data sets: Frequency of bugs and volume of unit tests over time. We will gather the frequency of bugs by recording the number of issues opened per unit time. We will gather the volume of unit tests by measuring the number of lines of code in all files within the test directory per unit time. The unit of time will be weekly.
3.Graph the data and observe to see if there's any relation.

**Instructions to run/compile our [code](https://github.com/gregnr/SoftwareEvolutionAnalysis/tree/master/src):**  

Install Node.js and its package manager NPM. See [these instructions](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager).   

Clone the repository:   
> git clone https://github.com/gregnr/SoftwareEvolutionAnalysis  

Navigate into the repository's directory. Run the command:   
> npm install   

This will download dependencies used by the program into a **node_modules** directory.   

Run the program by entering:   
> node src/main.js   

Follow the prompts on screen.
  
**Data sources (repos, posts, etc) used in our experiment:**    
* [jQuery](https://github.com/jquery/jquery)   
* [Angular.js](https://github.com/angular/angular.js)
* [Bootstrap](https://github.com/twbs/bootstrap)
