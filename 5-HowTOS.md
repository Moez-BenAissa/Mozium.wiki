This page aims to show some tricks and very useful or special cases.

# Write a Page
```java
// for web case the page must extends the MoziumWebElement

// the page must implement the MoziumWebPage and it is like a bean
public class ContactForm extends MoziumWebPage {

 // page's attributes 
 @WebLocator(identifier = "companyID", selector = Selector.xpath)
 private MoziumWebElement autoComplete_companyName;

 // pages's methods retrun the instance of the page
 public ConactForm(){
  // add some statements
  return this;
 }
}

// for web case the page must extends the MoziumMobileElement

// mobile page must extends the MoziumMobilePage
public class AccountPage extends MoziumMobilePage {

// attributes can be specified for Android and IOS
  @IosLocator(identifier = "//UIANavigationBar[1]/UIAButton[@name='logout']", selector = Selector.xpath
  @AndroidLocator(identifier = "com.accor.appli.hybrid:id/disconnectBtn", selector = Selector.id)
  private MoziumMobileElement btn_disconnect;

  public AccountPage verifyDetailOfLoyaltyCardBlock() {
     // some statements
     return this;
  }
}

	
```
# write a test
```java

// test class is just a java class that contains a set of tests. It is like a suite of tests

public class TestWebGeoServices {
// a Test must have the annotation @Test of TestNg [Not Junit]
// a Test should have @InjectData to inject the json data file in the test.
// a Test is a sequence of instantiation of pages and call of there methods. We should be able to read the the functional steps of the test's scenario.
    /**
     * Add here test specification and used data [optional]
     */
    @InjectData(json = "./data/map/Data-L11.json")
    @Test(groups = {"NotAuthenticated", "Geolocalisation"}, description = "RelatedJira or littel description")
    public void testMapService() {

        new ProductPage().openMapView();
        new MapViewPage().verifyLocatorsPresent().closeMapView().verifyMapViewIsClosed();
    }
}

```
# Verify that a text exists in the page

The commented code is working but it is not the best way to do it. It verify that the text value of the text_destination is present in the page.This way is usefull in some case but is very sensible to modifications. So we can  do it easier by checking only the presence of the text in the page.

```java
// Assertion.assertElementPresent(txt_destination);
// String actualDestination = LocalisationHelper.getElementValue(txt_destination);
// String expectedDestination = MoziumDataMapper.mapData("#destination").toUpperCase();
// Assertion.assertEquals(actualDestination, expectedDestination);

 String expectedDestination = MoziumDataMapper.mapData("#destination").toUpperCase();
 Assertion.assertTextPresent(expectedDestination);
```
# Click on element 
```java
//The click can be performed directlly from the element like the type or the select..;
element.click();

// but this kind of statement is not recommanded because you don't use the click of Mozium but you use the click of //Selenium
moziumElement.getWebElement().click();

// if you have a Mozium element that point on a list of elements and you want to click on the first element or all //elements

int i = 0;
while (i < options.getListElement().size()) {
    MoziumWebElement option = options.getListElement()[i];
    option.click(); 
    i++;
}
// There are also a utility class that help click on multiple elements used more for Mobile cases
MoziumClick.clickOnListByIndex(elementList, 0);
MoziumClick.clickOnSubElement(elementListContainer, by);

```
# Click on list of elements
```java
@AndroidLocator(identifier = "com.accor.appli.hybrid:id/search_result_title", selector = Selector.id)
private MoziumMobileElement destinationAutoCompletList;

MoziumClick.clickOnListByIndex(destinationAutoCompletList, 0);
MoziumClick.clickOnListByText(destinationAutoCompletList, "myDestination");
```
# Click on sub element
```java
@AndroidLocator(identifier = "com.accor.appli.hybrid:id/listView")
protected MoziumMobileElement countryAutocompletListContainer;
protected By countryAutocompletElementBy = By.className("android.widget.TextView");

MoziumClick.clickOnSubElement(countryAutocompletListContainer, countryAutocompletElementBy);
MoziumClick.clickOnSubElementListByIndex(countryAutocompletListContainer, countryAutocompletElementBy, 0);
MoziumClick.clickOnSubElementListByText(countryAutocompletListContainer, countryAutocompletElementBy, "country");
```

# Use of list of elements

```java
// this is an example to collect all the labels of a given html interface
private List<String> labelOption =  new ArrayList<String>();
int i = 0;
while (i < option_labels.getListElement().size()) {
    MoziumWebElement option_label = option_labels
           .setIdentifier("(//*[contains(@class, 'CLASS_NAME')])[" + String.valueOf(i + 1) + "]");
    option_label.initializeWebElement(false);
    labelOption.add(option_label.getWebElement().getText());
    i++;
}
```
# Which wait to use?
  > it is not recommanded to use Wait.implicitWait(15) but in some cases we do it to synchronse

Try folowing in stead (dynamic wait): 

```java
  int i = 0;
  while(MoziumLocalisationHelper.isElementNotPresent(msg_box) && i<5){
 	Wait.implicitWait(5);
 	i++;
 }
```
### Wait element which should be present with configured timeout
```java
Wait.waitUntilVisibleElement(optionsTotalPrice)
```
### Wait element which should be present with specific timemout

```java
Wait.waitUntilVisibleElement(FastCheckIn_WaitPage, 5)
```

### Wait element for condition with specific timemout
```java
	if (Wait.waitUntilVisibleElement(input_cardNumber, 5, false)) {
		completeForm(cardNumber, expirationMonth, expirationYear, securityCode);
	}
```

# Add a dynamic element

```java
MoziumWebElement btn_element = new MoziumWebElement();
 btn_element.setInputValue("#JsonDataValue");
 btn_element.setVariableName(" btn_element");
 btn_elemnt.setSelector(Selecotor.id);
 btn_elemnt.setIdentifier("submit");

 btn_elemnt.type();
 btn_elemnt.click();
```
# Add logs

```java
MoziumLogger.log(this.getClass().getName(), "Sort reservation history by previous stays", LogLevel.INFO);
MoziumLogger.log(this.getClass().getName(), "Bug raised when login", LogLevel.WARNING);
MoziumLogger.log(this.getClass().getName(), "Loose Session pb is not fixed yet", LogLevel.ERROR);

// Fail, and Unknon, Passed, Failed are used by Mozium, Developper can use only Info Warning and Error
```
# Asserts or verify?
```java
Assertion.assertElementIsNotPresent(link_logout);
// The assertion stop the tests when it fails. They add too new line in the report. You can add your specific log.
Assertion.assertElementIsNotPresent(link_logout, logout button is not displayed. The problem of last week can be back!);

Assertion.verifyElementIsNotPresent(link_logout, logout button is not displayed. The problem of last week can be back!);
// The verification will only send an error log in the report and dont stop tests when the assersion fails.
// It is important to use verification when you have just to check the GUI and assertion when the you verify the total price for example.
// The advantage of the verification is that is not stopping the tests and you can continue validating the rest of the //scenarion? You get the information in the report as errors. And you can filter to see them directlly.

```

# IsElementPresent
```java
btn_element.isElementPresent();
// This one is used to do some conditions in the code.
Assert.isElementPresent();
// this code is used to do the validation action as step of the scenario
MoziumLocalisationHelper.isElementPrensent(btn_element);
// This one is the same as the last one
```
# Manage Urls
```java
String url = Navigator.getCurrentUrl();
url.replace("http", "https");
```

# Maps data dynamically 
```java
String data = MoziumDataMapper.mapData("#keyJson");
input_Element.type(data);
```

# JavaSript execution
```java
// execute absolut js code
JavaScriptExecutor.excuteJS("your js code");
// execute js code related to an element
JavaScriptExecutor.excuteJS(element, "your js code");
//execute js code on an element with args
JavaScriptExecutor.excuteJS(element, "your js code", arguments);
```

# Upload a file
```java
Navigator.uploadFile(element, filePath);
```

# keyboard
```java
// For web 
KeyBoard.pressKey(Keys.A);
// We can access Mouse too
Mouse.moveToElement(element)

// For Mobile
keyBoard.hideKeyboard()
TouchAction.scroll(direction)
```
# Adding specific actions before each tests : like logout if logged!
