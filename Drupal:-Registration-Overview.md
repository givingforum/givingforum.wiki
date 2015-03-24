Add a Product
* Store>Add a Product>Create Registration

Add a Registration Type
* Structure>Registration>Registration Types>Add a Registration Type (must add field for salesforce opportunity id)
* When creating new registraiton type, must set permissions
* People>Permissions
* mirror permissions set for other reg types

Important for Authenticated Users
* View own registration
* Create new registration
* Register other accounts

Add a Pricing Rule
* Store>Configuration>Product Pricing Rules
* Ex: Different Price for active members
* Events remains the same
* Add a condition>User has role(s)
* Data Selector- don’t change
* Roles>active member
* Add a condition>User had field
* Data Selector- commerce line item (Product line item)
* Field- commerce product
* Add a condition>Data comparison
* Data Selector- commerce-line item:...(Product line item)>commerce-line-item:commerce-product...(Product)>commerce-line-item:commerce-product:sku (SKU)
* Operator>equals>
* Enter SKU in Data Value
* Action>Add>Set the unit price to a specific amount
* Amount>Value (in cents)...ex: 00 is 10000
* Actions can also include subtracting an amount from base price
* Can clone pricing rules to carry over some of the conditions/actions/etc.

Mappings
* best to use single value fields for easy integration with salesforce except multi-value picklists which do integrate
* To edit an existing registration type (ex: if added new fields to registration type):
* Structure>Salesforce>Salesforce Mappings>Find existing mapping for that registration type>Edit
* Field Map>Add another field mapping
* Properties>Select field>Select Salesforce field to map (make sure field exists in Salesforce first)>Directorion- Drupal to Salesforce
* To create mappings for a new registration type
* Structure>Salesforce>Salesforce Mappings>clone an existing reg mapping
* Change Label to reflect new registration type
* Change Drupal Entity Bundle to correct registration type
* Add additional field mappings 
* Once saved, should be below other mappings like account, contact, affiliations
