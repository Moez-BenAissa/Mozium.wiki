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
>            ---------------com/mozium/framework/config : all the config json files
> 
>            ---------------executions : all the testNg files
> 
>            ---------------execution/local: used to add local testNg config.Add .ignore to dont commit it
> 
>----tests
> 
>            ----- com.mozium.myProjectName.tests : here all the tests of your project

# How to add a test?
Lets take the example to add new test that do search on google page.

To do that I need to have a test class : TestGoogleSearch.java. 

This class will use a given data : data-searchGoogle.json. 

It's steps are built from the methods of the pages : GoogleHomePage.java and GoogleSearchResult.java

The execution will include this test : local_exec.xml, wich include the Mozium config : locla_config.json.



> PS : In the resources of the project, we have to add the repository org/openqa/grid/common, it is a Selenium constraint. So this directory should be added only for web projects.

## Test class

`package com.google.tests.search; `

`import org.testng.annotations.Test; `

`import com.mozium.myProject.pages.GooglePage; `

`import com.mozium.api.*; `

`public class TestGoogleSearch { `

`@InjectData(json = "./data/google/data-searchGoogle.json") `

`@Test(groups = "Google", description = "test the search google page") `

`public void testSearch() { `

   `new GooglePage(). `

   `openPage(). `

   `search(). `

   `verifyResult(); `

`} `

`@InjectData(json = "./data/google/googleSearchAccor.json") `

`@Test(groups = "Google", description = "test the search google page") `

`public void testOpenAccorSite(){ `

  `new GooglePage(). `

  `openPage(). `

  `findAccor().`

  `gotoAccor(); `

`} `
`}`

To remember :

* TestGoogleSearch Test is a suit of functional tests
* @Test :  a TestNG an annotation that indicates that the testSearch method is a test. It is used to manage tests (enable / Description / Group [useful in reports] / dependsOnMethods [managing dependencies between tests])
* @InjectData specify which data file to use with each test.
→ Note that the steps by reading a test we can directly identify its steps. 
By returning the page on every page of method, we can chain all steps in a single statement.


## Page class

A page is like a POJO or a bean. It has attributes that correspond to the HTML components used by the test and methods corresponding to behavior of the page.


`package com.google.pages; `

`import com.mozium.api.* `

`public class GoogleHomePage extends MoziumWebPage { `

`@WebLocator(identifier = "q", selector = Selector.name, value = "#searchedKey") `

`private MoziumWebElement input_Search; `

`@WebLocator(identifier = "btnG", selector = Selector.name) `

`private MoziumWebElement btn_Search; `

`@WebLocator(identifier = "//*[@id='vs0p1']", selector = Selector.xpath) `

`private MoziumWebElement link_Accor; `


`@Override `

`public String getUrl() { `

`return "http://www.google.com"; `

`} `

`public GooglePage openPage() { `

`Navigator.openUrl(getUrl()); `

`return this; `

`} `

`public GooglePage search() { `

`input_Search.type(); `

`btn_Search.click(); `

`return this; `

`} `

`public void verifyResult() { `

`// first way used fir condional case `

`boolean isPresent = MoziumLocalisationHelper.isElementPresent(input_Search); `

` if(isPresent){ //do some thing}`

`// second way : assertions will crash the test in negative case `

`Assertion.assertElementPresent(input_Search); `

`Assertion.assertElementPresent(input_Search, "add here your log information, used in the report"); `

`Assertion.assertEqualsToElementValue(input_Search, "Moez Ben Aissa"); `

`Assertion.assertEqualsToElementAttribut(input_Search, "class", "gsfi"); `

`Assertion.assertTextPresent("#searchedKey"); `

`// third way : verification will not crash the test in negative case, it will just add a log line in the report `

`Assertion.verifyElementPresent(input_Search, " your log information"); `

`} `

`}`

Building a page is very simple but it is very important to do it correctly.

To remember :
> * A page must always inherit MoziumWebPage or MoziumMobilePage.
> * MoziumWebElement or MoziumMobileElement are the elements of the page. They are described by the HTML component of the html page to be tested or the application page.
> * Standardization: It is better to prefix variable names by their HTML kinds. it facilitates the investigation later. see the [Namiming Convention page](https://github.com/Ben-MBA/Mozium/wiki/Naming-convention)
> * WebLocator is the descriptor of TestElements. It is composed of three fields. The identifier, the Selector (name / id / XPath / linkText / cssSelector ...) and value for certaints component (input / textArea / select ...)
> * For the mobile case you have IosLocator and Android Locator
> * #searchedKey When the value is described in a data file, you prefix the variable with #. Mozium takes care of  injecting the correct value during execution of the test.
> * openPage, search, verifyResult: Reflect the page behavior. The method generally references Pages for to link the action (we see it later in the tests)
> * Standardization: prefix is ​​the methods by "open" if the method is used for workers a page, "verfiy" if it is used to validate a page.
> * Navigator is a class exposed by the API Mozium order to manipulate browsers and HTML components. It is also found in the API classes: Wait, Mouse, KeyBoard, JavaScriptExecutor, Alert, Cookies, Window (See Java Doc for more info)
> * MoziumLocalisationHelper is a helper that Mozium exposed to checks on HTML components
> * Assertion assertion to make on different situations
> * input_search shows an example of TestElement. Through these objects Mozium exposes a full API to handle all kind of HTML components.

→ The APIs Mozium will be exhibited in the Appendix section. And in short everything in com.mozium.api. * Is used to describe pages.

→ For mobile case, the sperit is the same. We use the same sructure and same way. All what you have to change is : 
* Pages inherit from MoziumMobilePage.
* Use MoziumMobileElement in native pages and MoziumWebElement in web view pages.
* You have two locators for mobile to use : IosLocator and AndroidLocator.
* Use api/mobile for native actions.
* That's all. Assertions and other classes are used as same.

## data file
`{ `

`"fr":{`

      `"searchedKey":"google", `

      `"KeyTest":"test" `

   `}`

`}`

To remember :
* The data file format is Json
* A data file is a structure <key, value> for each language. this langage will be added in env var
* These keys will be referenced in the pages as follows: #key and then Mozium will parse and inject them.

## execution 

Once the tests are written, we passe to the execution step.

Several files will be put in place to manage executions.

TestNG the .xml files will have the responsibility to configure what tests to include in the execution. They refence 
the .json Mozium config file that will be responsible to set the parameters of execution.

The poom.xml file will define profiles that will point to the XMLs file. This configuration will be used if the test is started via maven.

### execution testNg file

`  <!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd" > `

`  <suite thread-count="4" verbose="0" name="Local Test suite [test suite]" `

`  parallel="tests"> `

`  <listeners>`

	`<listener class-name="com.mozium.core.session.ExecutionManager" />`

	`<listener class-name="com.mozium.core.session.TestManager" />`

	`<listener class-name="org.uncommons.reportng.HTMLReporter" />`

	`<listener class-name="org.uncommons.reportng.JUnitXMLReporter" />`

`  </listeners>`

`  <parameter name="configfile" `

`  value="./com/mozium/framework/config/Chrome-local-config.json"></parameter> `

`  <parameter name="protocol" value="selenium" />`

`  <test name="TestGoogle">`

`  <classes>`

`  <class name="com.mozium.google.tests.search.TestGoogleSearch">`

`  <methods> `

`  <include name="testSearch"></include>`

`  <include name="testOpenAccorSite"></include>`

`  </methods>`

`  </class>`

`  </classes>`

`  </test>`

`  </suite>`

To remember :
* This configuration file fully uses TestNG format.
* The listners are mandatory and they should not change their orders as well. It is used by Mozium for managing the lifecycle tests
* configfile points to the configuration we will see later in the execution parameters
* protocol param is used to indicate the context of the application if it is web or Mobile. Two values are allowed : selenium and appium
* <test> is the configuration of the tests that will be included in the performance
* thread-count & parallel will use to configure whether execution is parallel or sequential. In the case of parallel specifying the number of threads to run. It should generally correspond to the number of configured tests nodes.
→ This configuration is for for identification tests that will include. for details see the TestNG format.

### Mozium configuration file

`{`

    `"driverType":"webDriver",`

    `"timeOut": 10,`

    `"retryTestingCount":1,`

    `"highlightActiveElement": false,`

    `"localExecution": true,`

    `"generateFunctionalDoc" : false,`

    `"generateTechnicalDoc" : false,`

    `"extentx" : false,`

    `"verbose" : false,`

    `"hubUrl":"http://localhost:4444/wd/hub",`	

    `"browserName":"chrome",`

    `"version":null,`

    `"platform":"ANY",`

    `"startUrl":"http://www.accorhotels.com/fr/france/index.shtml",`

    `"proxyUrl":"http://yourProxyURl"`

`}`
 
To remember :
* This example is just for the web.
* The format of the configuration file is json
* timeOut: the timeout for each action performed by a MoziumElement
* generateScreenShotsOnFailure: Screenshot generated in the directory target/screenshot when a test fails.
* retryTestingCount: If the value of this parameter is > 1, each test that does not pass will be re-run as many times as the configured value. This concept is very useful because it eliminates the error kind of connection problem, slave master delay, slow site .... always a trace and one screenshot will be generated
* generateFunctionalDoc : generate a self-HTML-documentation managed by the logs added by the tester in his code.
* generateTechnicalDoc : generate a self-HTML-documentation by Mozium for each action. 
* The activation of these two parmas has an impact too in the generated Report. You can filter then by log level.
* localExecution indicates whether execution will be local or remote. local c-a-d Mozium that will be responsible for mounting the grid selenium. remote-c-d that testing while running they just connect to a remote grid via hubUrl parameter. mozium-remoteGridConfig is a project that contains the files esenble to build a remote grid. It contains a setup file that launches the grid in one click.
* browserName matches the browser on what we want to test our app
* browser version version
* platform correspond au système d'eploitation. Le mot ANY indique la détection automatique du OS
* hubUrl ce paramètre est très important. c'est le point de connectivité avec la grille de Selenium. Il indique l'URL du HUB.
* startUrl c'est l'URL qui va être lancée quand une session de test est lancée
* proxyUrl quand on a un proxy pour accéder à notre application à tester on le spécifie dans ce paramètre

Followin two examlpes of Mobile config. Don't forget to change your protocole to appium.

Android : 

`{`

        `"driverType":"androidDriver",`

        `"timeOut": 40,`

        `"retryTestingCount":1,`

        `"highlightActiveElement":false,`

        `"localExecution": true,`

        `"generateFunctionalDoc" : false,`

        `"generateTechnicalDoc" : false,`

        `"extentx" : false,`

        `"verbose" : false, `

        `"hubUrl":"http://localhost:4723/wd/hub",`   
 
	`"automationName":"appium",`

	`"platformName":"Android",`

	`"platformVersion":"",`

	`"deviceName":"Nexus 4",`

	`"app":"",`

	`"browserName":"",`

	`"newCommandTimeout":"100",`

	`"autoLaunch":true,`

	`"language":"fr",`

	`"locale":"",`

	`"udid":"yourID",`

	`"orientation":"PORTRAIT",`

	`"autoWebview":true,`

	`"noReset":false,`

	`"fullReset":false,	`

	`"bundleId":"",`

	`"androidPackage":"yourAndroidPackage",`

	`"appActivity":"yourAndroidAppActivity",`

	`"unicodekeyboard":"true",`

	`"resetkeyboard":"true"`

`}`

IOS : 

`{`
        `"driverType":"iosDriver",`

        `"timeOut": 40, `

        `"retryTestingCount":1,`

        `"highlightActiveElement":false,`

        `"localExecution": true,`

        `"generateFunctionalDoc" : false,`

        `"generateTechnicalDoc" : false,`

        `"extentx" : false,`

        `"verbose" : false, `

        `"hubUrl":"http://127.0.0.1:4723/wd/hub",`   
 
	`"automationName":"appium",`

	`"platformName":"iOS",`

	`"platformVersion":"9.2",`

	`"deviceName":"iPhone 6",`

	`"app":"",`

	`"browserName":"ios",`

	`"newCommandTimeout":"100",`

	`"autoLaunch":true,`

	`"language":"fr",`

	`"locale":"",`

	`"udid":"",`

	`"orientation":"PORTRAIT",`

	`"autoWebview":false,`

	`"noReset":false,`

	`"fullReset":false,	`

	`"bundleId":"yourAppbundelID",`

	`"androidPackage":"",`

	`"appActivity":""`

`}`

Pease have a look on this link for more details : [Default-capabilities-flag](http://appium.io/slate/en/master/?ruby#the-default-capabilities-flag)

### poom.xml file

`  <profiles> `

`  <profile> `

`  <id>P_Chrome-Local</id> `

`  <activation> `

`  <activeByDefault>true</activeByDefault> `

`  </activation> `

`  <properties> `

`  <testConfig.xml>./src/main/resources/local-Chrome-testing.xml</testConfig.xml> `

`  </properties> `

`  </profile> `

`  <profile> `

`      <id>P_Firefox-Local</id> `

`      <activation> `

`          <activeByDefault>true</activeByDefault> `

`      </activation> `

`      <properties> `

`      <testConfig.xml>./src/main/resources/local-Firefox-testing.xml</testConfig.xml> `

`      </properties> `

`  </profile> `

`  <profile> `

`      <id>P_Chrome-Prod</id> `

`      <activation> `

`          <activeByDefault>true</activeByDefault> `

`      </activation> `


`      <properties> `

`      <testConfig.xml>./src/main/resources/prod-Chrome-testing.xml</testConfig.xml> `

`      </properties> `

`  </profile> `

`  </profiles>`

To remember :
* Configuration profiles will be used when launching the tests via mvn test -p Profile
* This configuration is useful when you launch tests via Jenkins 

# How to execute a test?
Many ways to launch tests are alowed.

## Using TestNG
Launch tests using the eclipse plugin.
## Using Maven
Launch tests using maven : mvn clean test
## Using Jenkins
Launch tests via jenkins using mvn too with more params like : 
`clean test -PGoogleSearchTests  -Denvironment="prod" -Dmaven.clean.failOnError=false -Dbrowsermode="smartphone" `-Dlanguage="fr" ....`

# How to Analyse reports?
There are many ways to analyse the failed tests. 
Mozium generate logs, html documentation, and reports. It manage also the error messages in order to be more expressive and simpler.
Reports and documentations are illustrated with screenshots for web or mobile case.

All the results are generated in the target directory.

## Log
When you launch tests locally via eclipse for examle you can see directlly the Mozium error messages in the console.
Mozium generate a log file also but it is used more for the advanced investigation.

## Documentation auto-generated

The self-html-generated documentation are used to describe all the steps of the scenarios with screenshots.
Two type raised. One verbose and generated by Mozium with technical level of log. It cover all the steps of the test.
The second is managed by the tester; It generate the info, worning or error logs added by the tester in the code.
Both generate errors with scrrenshot and Mozium messages.
These documentations can be archived in order to see the modifications from version to another.

## Report

Mozium generate two mean reports: ReportNg and ExtentReport.
ReportNg give you a good view when you configure your textNg file by tests. You get a projection on all your functional area if for example each test cover a functional area.
The ExtentReport is used in all cases. But in orter to be well used you should configure your tests as well. In fact, I advice to add groups for your tests : "Authenticated" / "NotAuthenticated" then second level, functional areas like "Account" / "Social Network" and you can add for each group sub groups.
ExtentReport will add for you filters to use as well your report.
Another filter that can help you also is about the filter of log levels.
For more infor refer to this link : [ExtentReport](http://extentreports.relevantcodes.com/)
One other strong feature in this report is the archive of the reports : already in Beta verson. Once you install all, you have only to activate the option on Mozium : "extentx"

## In jenkins

Jenkins is only the CI tool. It uses Mozium like in locally. I recommand just to orgenize your jobs by context of executions. and to build a monitoring view in order to have a global dashboard of your tests.
In each job you can add for example an HTML desription to add references to the generated reports : 

`<!DOCTYPE html>`

`<html>`

`<head>`

`<style>`

`.report:link, .report:visited {`

    `background-color: green ;`

    `color: white;`

    `padding: 14px 25px;`

    `text-align: center;`

    `text-decoration: none;`

    `display: inline-block;`

`}`

`.report:hover, .report:active {`

    `background-color: #ff8336;`

`}`

`</style>`

`</head>`

`<body>`

`<pre>`

`This job test the project <strong>MyCompany-WebSite-project</strong>  project. `

`The context exection is  : `

`{`

  `<strong>Laguage </strong>     = fr`

  `<strong>browSermode </strong> = desktop`

  `<strong>environment </strong> = recette`

  `<strong>country</strong>      = france`

`}`

`Below the execution results links : `

`</pre>`

  `<a class="report" href = "ws/Myproject/target/extent-reports/MyExtenReportName.html" target="_blank" stype=""> Extent Report </a>`

  `<a class="report" href = "ws/Myproject/target/surefire-reports/html/index.html" target="_blank" stype=""> ReportNg Report </a>`

  `<a class="report" href = "ws/Myproject/target/documentationFunc" target="_blank" stype=""> Functional docs </a>`

  `<a class="report" href = "ws/Myproject/target/documentationTech" target="_blank" stype=""> Technical docs </a>`

`</body>`

`</html>`
