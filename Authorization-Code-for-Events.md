Site administrators can create an authorization code for specific events which will force users to enter a code in order to move on to registeration. This could be used if you want to restrict registration for an event to a specific group.

To add an authorization code, follow the steps below:

* Add authorization code field to line item types. Screenshot: http://www.awesomescreenshot.com/image/504056/d84d57c81172a21f82c9331f33fd3ecd

* Add some custom CSS to tell it to only display on one event. Screenshot: http://www.awesomescreenshot.com/image/504069/fa01c6c94d21f6746137d762852cc6b0

CSS:

`/* -- displays auth code on following events -- */`
`#node-event-733 #edit-line-item-fields-field-authorization-code {display: block;}`

`/* -- hides auth code on all other events -- */`
`#edit-line-item-fields-field-authorization-code {display: none;}`

* Create a rule that should only apply to one product based on sku. Screenshot: 
http://www.awesomescreenshot.com/image/504080/5b0833919250909808d6863fea10014d

This Rule will show a message when the code is wrong. If the code is wrong, the rule should clear the contents of the shopping cart. If the code is correct, proceed as normal – product is added to cart.