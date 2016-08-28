Following the project installation section our project will have this structure : 
 > ----main
 >
 >            ----- java
 >
 >            ---------com.mozium.myProjectName.pages : here we put all the pages
 > 
 >            ---------resources
 > 
 >            ---------------data : all the json data config
> 
>            ---------------mozium/config : all the config json files
> 
>            ---------------executions : all the testNg files
> 
>            ---------------execution/local: used to add local testNg config.Add .ignore to dont commit it
> 
>----tests
> 
>            ----- com.mozium.myProjectName.tests : here all the tests of your project

# How to add a test?

## Test class
## Page class
## data file
## execution testNg file
## Mozium configuration file
## poom.xml file

# How to execute a test?
## Using TestNG
## Using Maven
## Using Jenkins

# How to see reports?
## Log
## Documentation auto-generated
## Report
## In jenkins

# How to change my configuration
Here we seeks about the mozium configuration. The execution configuration can be managed with the TestNg standar way.
You manage way to execute test : sequentialy or in parallel. Number of thread. Include exclude tests...
About the Mozium configuration you have two parts : 
## Common configuration
## specific configuration
### Web
### Mobile