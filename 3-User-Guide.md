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





## Page class

A page is like a POJO or a bean. It has attributes that correspond to the HTML components used by the test and methods corresponding to behavior of the page.


`package com.google.pages; `

`import com.mozium.api.* `

`public class GooglePage extends MoziumPage { `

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