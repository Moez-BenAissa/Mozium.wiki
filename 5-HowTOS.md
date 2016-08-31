This page aims to show some tricks and very useful or special cases.

# Write a Page

# write a test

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

# Click on list of elements
```java
@AndroidLocator(identifier = "com.accor.appli.hybrid:id/search_result_title", selector = Selector.id)
private MoziumMobileElement destinationAutoCompletList;

MoziumClick.clickOnListByIndex(destinationAutoCompletList, 0);
MoziumClick.clickOnListByText(destinationAutoCompletList, "myDestination");
```
# Click on sub element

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

# Switch to Frame

# Switch to Window

# IsElementPresent

# Manage Urls

# Maps data dynamically 
