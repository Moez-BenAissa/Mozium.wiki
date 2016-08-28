# Project Instalation

## Prerequisites

Mozium is multi operating system.
You should jsut have : 
* Java 7 or more
* Eclipse
* Plugin eclipse: TestNG
* Maven 3
Mozium should be deployed in the entreprise Nexus.  

## Instalations steps
Step 1 : Create a Maven project in your eclipse.

Step 2 : Add dependecy of Mozium in your pom.xml
      > <dependency>
>       <groupId>com.mozium</groupId>
>       <artifactId>Mozium</artifactId>
>       <version>1.0.3</version>
>       </dependency>

Step 3 : Enjoy developping tests with Mozium API
The project of test should be composed in three parts : 
 1. main/java : to add all the pages of your test projects. This pages will be like a librery to build your test steps
 2. main/resources : this part contains three parts too : 
     * data : to set in all the data of the project
     * execution : to set all the testNg xml files where you add all the execution configuration that includes the stack of tests to be run. 
     * onfiguration : to add in the repo com.mozium.configuration you execution configuration related to Mozium and Selenium or Appium configuration.

You find more details in the user guide document.

# Tools Installation
## Grid Instalation
## Appium Installation
### Android
### IOS
