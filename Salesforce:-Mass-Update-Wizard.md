## TRIGGER UPDATE TO ALL AFFILIATION RECORDS

* Install Mass Update Wizard from AppExchange at https://appexchange.salesforce.com/listingDetail?listingId=a0N300000016cvQEAQ
* Remove API restrictions – you will need to do this for each of your active profiles 
* Setup >> App Setup >> Installed Packages >> Mass Update Wizard >> Disable Restrictions (This will give the Wizard access to custom objects)

Screenshot: https://www.diigo.com/item/image/4kvtm/xrg0

### Create new custom field on the Affiliation Object
Setup >> Create >> Objects >> Affiliation >> Custom Fields & Relationships >> New
* Data type – Text 
* Field label – Mass Update
* Length – 1 
* Visible for all profiles 
* Do not add to any page layouts

### Select Mass Update Wizard from App menu

### Follow steps in screen capture below
* Select Affiliation object
* Set the filter to return all Affiliation records
* Select Mass Update field for update
* Enter value for update (value you select doesn't matter as long as it's a character)
* Click “Find Records” button
* Click “Update Records” button

Screenshot: https://www.diigo.com/item/image/4kvtm/yo2t