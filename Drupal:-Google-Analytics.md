# What Is Google Analytics

Google Analytics is a service offered by Google that generates detailed statistics about a website's traffic and traffic sources and measures conversions and sales. Google Analytics can track visitors from all referrers, including search engines and social networks, direct visits and referring sites. Google Analytics helps you understand where your site visitors are coming from and what they're looking for on your site.

If you haven't already set up a Google Analytics account for your site, go to: http://www.google.com/analytics.

# Getting Set Up in Drupal

To configure Google Analytics in Drupal go to https:/www.yourrasite.org/admin/config/system/googleanalytics or
Configuration --> System --> Google Analytics and add your Web Property ID. This ID is unique to each site  and is in the form of UA-xxxxxxx-yy.

By default, Google Analytics provides information on how users are taking advantage of your site such as the number of sessions (formerly "Visits"), geographic location, browsers/mobile devices, what pages get the most traffic, and how long users are staying on the site.

# Tracking Active Members Through Custom Variables

In Drupal, you can easily set up a custom variables to track specific users types, such as active members, or behaviors on your site.

At the bottom of the admin/config/system/googleanalytics page is a collapsed section called 'Custom Variables'. In that section, you can add up to 5 custom variables to be sent to your Google Analytics account.

For each variable, you have to choose:

* a name (this can be whatever you want, but try to choose something simple and clear)
* a value (select using the Drupal interface to choose a token)
* the scope (Page, Visitor, or Session, more info on that at 

To create a new variable, choose a name and scope and then place the cursor in the corresponding 'Value' textbox. Click on the 'Browse available tokens' link at the bottom of the collapsible section. A pop up will appear, and you can select the token you want sent with that custom variable. 

In order to track active members and other user roles, try naming your variable "Role" and selecting "[current-user:role-names]" as the Value. The scope can remain Page.

In the next few days, you should begin to see your data flow into Google Analytics. The custom variables are under the 'Audience' section. Here you should see the "Role" custom variable listed. Click through the Role link to see your data about active members, anonymous users, and authenticated users!

If you want this data to display in your Dashboard, select "+Add Segment" then "+Create New Segment." Under "Advanced" select "Conditions." From the first drop down select "Custom Variables" and the the corresponding Value. In the example above, this would be Custom Variable Value 1. Leave the second drop down as "Contains" and then click into the text box to see your options. Select "authenticated user, active member" and then click Save. You'll now be able to pull up your Active Member Role segment at any time.

# Excluding Staff from Google Analytics Reporting

In order to have accurate data, you'll want to exclude your staff members sessions in Google Analytics. To do so, select the "Roles" tab in the "Tracking Scope" section of the admin/config/system/googleanalytics page.

There click the radio button for "Add to every role except the selected ones" and then select staff, staff admin, and forum support. This will exclude these roles from all tracking, giving you a more accurate picture of the how the public and your members are using your site.

# Tracking Individual Members Through Custom Variables
The steps and process are nearly identical to the steps taken to track users by Role, but this allows you to see these details at an individual level.

In Drupal, at the bottom of the admin/config/system/googleanalytics page expand the section called 'Custom Variables'. In that section, add a new custom variable.  Set the name to "User", and enter the Token [current-user:redhen-contact] in the Value column and then set the scope to "Visitor".

Now that Visitors are tracked per person you can drill down into their activity.  For a quick look in Google Analytics you can use the left navigation pane, go to Audience>Custom>Custom Variables.  THen in the right pane choose the Primary and secondary dimensions.  Now that you have role and user you can use Role as a primary and User as a secondary or if you have already isolated the using segments, you will only need 1 dimension for users.

# Need More Help?

The folks at Google have all the resources you need at https://support.google.com/analytics. Or if you're looking for something more specific to your work as a regional association, try contacting the Forum's Google Analytics listserve at ragoogleanalytics@lyris.givingforum.org.