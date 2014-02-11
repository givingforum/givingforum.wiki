# TRIGGER UPDATE TO ALL AFFILIATION RECORDS

1. Install Mass Update Wizard from AppExchange

a. https://appexchange.salesforce.com/listingDetail?listingId=a0N300000016cvQEAQ
b. Remove API restrictions – you will need to do this for each of your active profiles 
c. Setup >> App Setup >> Installed Packages >> Mass Update Wizard >> Disable Restrictions (This will give the Wizard access to custom objects)

![](https://www.diigo.com/item/image/4kvtm/xrg0)

2. Create new custom field on the Affiliation Object
a. Setup >> Create >> Objects >> Affiliation >> Custom Fields & Relationships >> New
i. Data type – Text 
ii. Field label – Mass Update
iii. Length – 1 
iv. Visible for all profiles 
v. Do not add to any page layouts

3. Select Mass Update Wizard from App menu

4. Follow steps in screen capture below
a. Select Affiliation object
b. Set the filter to return all Affiliation records
c. Select Mass Update field for update
d. Enter value for update
e. Click “Find Records” button
f. Click “Update Records” button

