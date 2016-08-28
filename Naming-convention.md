**All the code should respect Java convention !**
#Global

##Page object

Package : com.accor.pages.{projectName}.{appFunctionalPart}

Class name : {pageDescription}{type}

Page object type :
* Page
* Component
* Form
* Popin
* Popup
* Object

##Test script

Package : com.accor.tests.{projectName}.{appFunctionalPart}

Class name : Test{testDescription}

#Page object
## Attributes

Structure : `private {type}_{fonctionnalDefinition}`

Try to use these following types :
* btn
* link
* input
* field
* select
* img
* chbox
* icon
* div
* span
* iframe
* list
* ...

Ex :
* btn_close
* input_fromDate
* div_hotelDescription

## Methods

Structure : `public {pageObject} {action}{functionalDescription}`

Mostly methods should return the instance of the class with `return this;`
For the others, they should have {action} = get

Common action :
* goTo (for navigation methods)
* verify (for technical verification methods)
* check (for functional verification methods)
* get (for methods which don't return the pageObject)

Others' actions must be a verb like search, start, close, ...

Try to call the methods with a functional behavior (except for verify method which will be technicals methods)

Ex :
* goToNewReservation
* fillForm
* verifyPaymentFieldIsVisible

Bad ex :
* clickOnlineCheckin (click is not functional)
* inputAdress (input is not a verb, prefer fill)


