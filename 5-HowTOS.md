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
# Click on element options

# Click on list of elements

# Click on sub element

# Which wait to use?

# Add a dynamic element

# Add logs

# Asserts or verify?

# Switch to Frame

# Switch to Window

# IsElementPresent

# Manage Urls

# Maps data dynamically 
