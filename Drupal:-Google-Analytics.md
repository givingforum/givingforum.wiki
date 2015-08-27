# What Is Google Analytics

Google Analytics is a service offered by Google that generates detailed statistics about a website's traffic and traffic sources and measures conversions and sales. Google Analytics can track visitors from all referrers, including search engines and social networks, direct visits and referring sites. Google Analytics helps you understand where your site visitors are coming from and what they're looking for on your site.

If you haven't already set up a Google Analytics account for your site, go to: http://www.google.com/analytics.

# Getting Set Up in Drupal

To configure Google Analytics in Drupal go to https:/www.yourrasite.org/admin/config/system/googleanalytics or
Configuration --> System --> Google Analytics and add your Web Property ID. This ID is unique to each site  and is in the form of UA-xxxxxxx-yy.

By default, Google Analytics provides information on how users are taking advantage of your site such as the number of sessions (formerly "Visits"), geographic location, browsers/mobile devices, what pages get the most traffic, and how long users are staying on the site.

# Tracking Active Members Through Custom Dimensions

In Drupal, you can easily set up a custom dimenesion to track specific users types, such as active members, or behaviors on your site.

Step 1: Create a Custom Dimension in GA

First you need to set up the Custom Dimension in Google Analytics.

Sign in to Google Analytics
Select the Admin tab and navigate to the property to which you want to add custom dimensions
In the PROPERTY column, click Custom Definitions, then click Custom Dimensions
Click New Custom Dimension.
Add a Name, such as “Active Members”
Select the Scope to be “User” 
I* Check the Active box to start collecting data
Click Create
Step 2: Configuration in Drupal

Next, you want to go into Drupal and navigate to the admin/config/system/googleanalytics page. At the bottom of the page, there are sections for ‘Custom Dimensions’ and ‘Custom Metrics.’

To create a new dimension, expand the Custom Dimensions section and click on the ‘Browse available tokens’ link at the bottom of the section. A pop up will appear, and you can select the token you want sent with that custom dimension. In this case, use “[current-user:role-names]”. Add this token to the Value field and save.

Step 3: Viewing Your Data

Back in Google Analytics, you should begin to see your data flowing within a few hours. If you want this data to display in your Dashboard, select ”+Add Segment” then ”+Create New Segment.” Under “Advanced” select “Conditions.”

From the first drop down select “Custom Dimensions” and the the corresponding Value. In the example above, this would be “Active Members.” Leave the second drop down as “Contains” and then click into the text box to see your options. Select “authenticated user, active member” and then click Save.

# Excluding Staff from Google Analytics Reporting

In order to have accurate data, you'll want to exclude your staff members sessions in Google Analytics. To do so, select the "Roles" tab in the "Tracking Scope" section of the admin/config/system/googleanalytics page.

There click the radio button for "Add to every role except the selected ones" and then select staff, staff admin, and forum support. This will exclude these roles from all tracking, giving you a more accurate picture of the how the public and your members are using your site.

# Tracking Individual Members Through Custom Variables [NEEDS UPDATING TO CUSTOM DIMENSIONS]
The steps and process are nearly identical to the steps taken to track users by Role, but this allows you to see these details at an individual level.

In Drupal, at the bottom of the admin/config/system/googleanalytics page expand the section called 'Custom Variables'. In that section, add a new custom variable.  Set the name to "User", and enter the Token [current-user:redhen-contact] in the Value column and then set the scope to "Visitor".

Now that Visitors are tracked per person you can drill down into their activity.  For a quick look in Google Analytics you can use the left navigation pane, go to Audience>Custom>Custom Variables.  THen in the right pane choose the Primary and secondary dimensions.  Now that you have role and user you can use Role as a primary and User as a secondary or if you have already isolated the using segments, you will only need 1 dimension for users.

# Need More Help?

The folks at Google have all the resources you need at https://support.google.com/analytics. Or if you're looking for something more specific to your work as a regional association, try contacting the Forum's Google Analytics listserve at googleanalytics@lists.givingforum.org.