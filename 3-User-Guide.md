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
`private MoziumElement input_Search; `

`@Locator(identifier = "btnG", selector = Selector.name) `
`private TestElement btn_Search; `

`@Locator(identifier = "//*[@id='vs0p1']", selector = Selector.xpath) `
`private TestElement link_Accor; `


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