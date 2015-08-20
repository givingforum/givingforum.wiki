# Main Components 

1.	Event page in Drupal
2.	Campaign in Salesforce (if syncing)
3.	Registration Type (if taking registrations through Drupal)
4.	Product (if taking registrations through Drupal)
5.	Permissions (if taking registrations through Drupal)
6.	Salesforce Mappings (if syncing)

# Creating the Event in Drupal

1.	Content>Create>Event
2.	Fill out the fields with event specific information. Required fields are marked with a red asterisk (see screenshot for further detail based on the Forum’s set-up) http://www.awesomescreenshot.com/image/500729/be5336f8b315a535bf6c1a1248b8a0bd 
3.	Click Save on the bottom of the page

# Checking the Campaign in Salesforce

Creating the event in Drupal first will automatically create the campaign in Salesforce and pre-fill some of the key fields
1.	Find the campaign in Salesforce 
2.	Fill out any additional fields that aren’t mapping from Drupal. (see screenshot for further detail based on the Forum’s set-up) http://www.awesomescreenshot.com/image/500762/8404eb6eed3a238a715e2bf4a4f2cb71 
3.	If taking registrations through Drupal, the system will automatically create campaign members and opportunities for each registration

# Taking Registrations Through Drupal

## Registration Type
Structure>Registration>Registration Types

This is like the registration form users will see. You create the fields of information you need to collect here. It also has the basic information you need to sync with Salesforce and create the campaign member record. You do not need to include fields like name, title, organization, or email as that all will pull from their Drupal profile/Salesforce contact record.

You won’t need to create one for each event but will have a couple that you re-use based on the different information  you need to collect for that event. Ex: in-person event, conference call or webinar, annual conference

Each site comes with Default and Event Registration
•	If creating a new registration type, use these as a template for which fields to include
•	All new fields will need to be mapped to Salesforce to properly sync to the campaign member record

Example:  http://www.awesomescreenshot.com/image/500798/c6b98f401360b52df7430f446d09d262

## Product
Store>Products

You will create a new product or products for each event. This is where you set your registration price and will create the opportunity record in Salesforce

Creating a new product
1.	Add a product
2.	Create registration
3.	Fill out the fields with event specific information. Required fields are marked with a red asterisk (see screenshot for further detail based on the Forum’s set-up) http://www.awesomescreenshot.com/image/500823/21f9484eb15cd83098332fff406d7cb7
4.	Click Save on the bottom of the page
5.	Click on “edit” next to the product, and scroll down to “Registration Settings”
6.	You may to adjust some of the registration settings. (see screenshot for further detail based on the Forum’s set-up) http://www.awesomescreenshot.com/image/500888/773b4be54e8ebd25444f64c6c18ad426

## Permissions
People>Permissions

Each registration type has its own set of permissions. You’ll want to confirm that everything is checked properly to have the correct users have access to creating registrations, editing registrations, and cancelling registrations.

See screenshot for further detail based on the Forum’s set-up: http://www.awesomescreenshot.com/image/500898/7139c1f2dbabf3b91c6abf8ba3c813d4

## Salesforce Mappings
Structure>Salesforce>Salesforce Mappings

If you’ve created a new registration type or edited an existing registration type, you’ll want to go to the Salesforce mappings so that the campaign members will be created properly.

Creating a new mapping for a new registration type
1.	Clone an existing registration mapping
2.	Change Label to reflect new registration type
3.	Change Drupal Entity Bundle to correct registration type
4.	Add any additional field mappings for custom fields on that registration type
See screenshot for further detail based on the Forum’s set-up: http://www.awesomescreenshot.com/image/500918/dc09e60944279b0edb2a2e43bd61292c

# Event Callout Image Dimensions

Set the max resolution to 200x150

# Event Listing Does Not Appear

If your event listing is not showing, try clearing the cache on your site by hovering over the Home icon in the admin menu, then selecting "Flush all caches." This is a hiccup with the Search API Index. Events should return instantly.