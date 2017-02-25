# Why a Framework ?

Selenium is a library, it is not a Framework. In addition, native Selenium actions are not really compatible with all browsers and even more used as the click, for example. This is explained by the different and specific behavior of each browser.
Selenium is the best choice for automated functional tests but it takes a lot of effort of adaptation and implementation of work-arrownds to have a good result. This effort is really expensive.
Another very costly phase is the maintenance of tests. Selenium is not the right solution to facilitate this. Indeed, apart from the Screen-Shot, it provides no means of reporting or analysis. Even the error messages are very technical to be easily entered.
For these reasons, Selenium alone is not the radical solution about automated tests.
In addition, if we write our tests directly with a library you become very dependent on it. And if it changes its interface, you have to change all your tests and sometimes even throw your tests because the library is no longer supported (case Selenium 1).
For all these reasons and many others choose to go through a testing framework is the best solution. This Framework should be easy to set up, easy to learn, helps to accelerate the production of writing tests and greatly facilitates their support.
It must also meet the following challenges:
*  Facilitate the writing and reading tests
* Encapsulate complexities pilot tests and enable test engineers to interface only with libraries implemented
* Reuse of business functionality tests
* Develop new tests quickly
* Facilitate support and modification of tests based on application changes
* Facilitate debug and investigate to quickly fix errors
* Ability to replace pilots or external tools without having to change the tests
* Outsource data and run tests with multiple data
* Facilitate the integration of third-party tools
* Support continuous integration
* Run tests on different platforms / environments
* Provide a configurable execution
* Planification of executions
* Manage the dependencies between tests
* Re-run error in tests to reduce the number of error
* Manage / Maintain test execution logs
* Capture the screens when the test fails to help report any defects promptly
* Ensure timely execution, controlled and configurable - parallel executions
* Ensure dashboard capable of rising results with:
    *  Simple messages easily compréhenssibles
    *  Reports with relevant contained
    *   Generate auto-documentation of the tests
    *   Add reports with many levels of logs : debug, worning, error...
    *   Add report with screenshot of all steps to follow the scenarios

# Mozium presentation


Mozium Framework is a key in hand automated testing based on Selenium WebDriver and Appium which integrates a set of tools and concepts for the implementation of an automation strategy of rapid tests, easy and sustainable over time.
Mozium Framework is a test automation for web applications covering the functional requirements or regression tests. It is designed with Java standards Pattern design and enhances the use of standards test design patterns such as [Page Object Pattern](https: //code.google.com/p/selenium/wiki/PageObjects) or [Data Driven Testing](https://en.wikipedia.org/wiki/Data-driven_testing). It also reinforces the application of best practices in the writing test scripts. It also offers simple interfaces, which standardized writing for the web and the mobile tests and accelerate their productions while hiding the complexity of Selenium and other used components.
Mozium also offers a set of analysis tools, reporting and investigation facility to support testing.

# Global test design
TestDesign : 

![Test Design](https://github.com/Ben-MBA/Mozium/blob/master/images/TestDesign.png)

Mozium Design: 

![Mozium Design](https://github.com/Ben-MBA/Mozium/blob/master/images/MoziumDesign.png)

Global Design: 

![Global Design ](https://github.com/Ben-MBA/Mozium/blob/master/images/GlobalDesign.png)

Two main layers will be set up to write the tests. The first encapsulates Mozium that wraps itself a set of software libraries. The second encapsulates the tests. This layer is composed of four parts:
• Tests (were a result of functional tests)
• Pages (a business layer that is used to describe the stages of testing)
• Data (all the input data for each test)
• Execution (were the executions configuration files)


# Plateform architecture

Global Test Lab architecture : 

![Global Test Lab Architecture](https://github.com/Ben-MBA/Mozium/blob/master/images/TestLab.png)

Seleium Grid is the core of this architecture. In fact the hub will manage all the tests requests to run them in the right node. 
All the architecture can be deployed in the same physical machine, multiple machines or virtual machines.
The best configuration is to distribute the charge in multiple support configuration (if we can).
Mobile platform can be related to the hub of the deployed grid to. We can setup the Appium alone but we can use it by passing by the hub. It is recommanded in order to see get all in one grid dashboard.


FULL PRESENTATION IS : [Here](https://github.com/Ben-MBA/Mozium/blob/master/Mozium-fr.pptx)
