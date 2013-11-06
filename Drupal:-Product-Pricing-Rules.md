# Step 1: Create a registration product

Store > Products > Add a product > Create Registration 
* Create and write down the Product SKU (e.g. Fall-Conference-2013). You need to use this later to set up the pricing rules.
* Add title. 
* The price you enter for your registration product is the non-member rate. (e.g. 00.00)
* Save.
* Re-open for additional settings, such as setting an event capacity, registration open/close dates, setting up email reminders, and allowing multiple registrations.

# Step 2: Create an event 

Content > Add Content > Event
* In the Registration box, select the product you just created.

# Step 3: Add product pricing rules with conditions

The purpose of this pricing rule will be to create a discounted registration rate for members attending Fall Conference. Do not create pricing rules in Internet Explorer because I.E. will not show the drop-down pricing rules that you need to select.

Create rule:

Store > Configuration > Product pricing rules > Add a pricing rule 
An example name to enter is Fall Conference Member Discount. Then Save. Tags are optional.

Now add three conditions:

_First condition:_

Click Add a Condition > User has role (might have to scroll down to find) 
* Further down on the same page, under Roles / Value, select Active Member in the box. Then Save.

_Second condition:_

Click Add a Condition > Entity has field (might have to scroll down to find) > In Data Selector drop-down pick commerce-line-item (Product line item)
* Further down on the same page under Field / Value, pick commerce_product

_Third condition: _

Click Add a Condition > Data Comparison > commerce-line-item… (Product line item) > commerce-line-item-commerce-product… (Product) > commerce-line-item: commerce-product-sku (SKU) > Continue

**Note: **If you see … after a selection it means there are more choices if you pick it. If you don’t see …, then there aren’t more choices.

Value should say equals. In the Data Value box, this is where you enter your registration product name that you  created in Step 1 (e.g. Fall-Conference-2013).

_Step 4: Set the pricing discount:_

Click on Add action > Set the unit price to a specific amount > Enter amount in Amount/Value that you need it to be in cents (e.g. for $100, enter 10000 as the value)
* Further down on the page, Price component type value should be Base price and Price Rounding Mode Value should be Do not round at all.

**Note:** You can watch a demo by Tauno about setting up this product pricing rule here (at around 24 minutes) http://www.givingforum.org/s_forum/docs/Webinars/Event-Registration-Types-Tauno-050213/lib/playback.html