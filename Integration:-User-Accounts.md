# Register a New User

We'll need the ability to add individual RA content for users when they click Register New Account. Each RA should explain what it is and what users will get. Since it's only asking for username (email) and password, it won't be enough. Please let me know where we can edit it as I can't see the login screen once I'm logged in already (which makes sense, of course).

My understanding is that all user accounts will be created via IMPak or Salesforce - and that we will be syncing that contact data back to the user accounts. Regardless of the workflow, we can't address this until we understand where we are headed in terms of CRM integration.

I'm kicking this to the "Backlog" b/c we can't address it currently. This is also part of the feature work that we've proposed to address hourly, once we sort out the contractual stuff - again, b/c the way that we move forward is entirely dependent upon how data is being synced (or not synced) with the two CRMs.

We'll need JR's input on this when we speak with them on Tuesday. We can update this ticket then. I'll kick it back to you in the interim. My take on this is consistent with what we discussed earlier -- we need to collect more information from users registering for an account and assign them a Dashboard User Role. These users need to be given information by each RA why they're opening this account and what are the benefits for doing so. In fact, they should be given a choice to call/email the regional.

If this is a legitimate member, then RAs can create a record in Salesforce and sync that record with the Drupal contact record. If it's a new user, then Dashboard User Role is created, contact record gets created and syncs to Salesforce, RAs act on it and any revisions to the record in Salesforce will sync back to Drupal.

# Non-authenticated Users
 
The Tech Group has been working with ThinkShout to determine how to handle the creation of new user accounts. We think we’ve worked out a solutions as outlined below, which is under review by ThinkShout.
 
User with a RedHen contact record that needs to create a new user account:
 
* Whether this user clicks on the login link or attempts to register for an event, we’ll place a text block on the login screen that prompts him/her to “Set your password”. 
*Assumption – all users have both contact and user records in Drupal.
*Purpose – hide the fact that they’re actually creating a new user record as this action seems to confuse most folks.
 
*User account creation screen asks only for an email address, goes through the process of email verification and brings the user back to the site to set a password. Once the user is done, it’s very important that we take him/her to the Profile tab/page that displays the contact record information and allows editing. We plan to place a text block through context there that asks the user to confirm that the information we have in the database is correct. If not, the user can edit it. After that, the user clicks to proceed, gets redirected to the homepage and is already logged in.
 
User with no RedHen contact record creating a new user account:
 
Same exact steps that take the user to the Profile tab/page (contact record) after setting the password. The required fields for the contact record are:
*First Name
* Last Name
* Organization
* Title
* Email (can already be prefilled since we got it for the user account)
* Phone
 
All other fields aren’t required.
 
We understand that the user can simply bail from this page and not complete the required contact record fields, but there’s not much we can do about that. Our messaging on the page will explain that they won’t be able to take advantage of any member benefits or registration discounts. If they still want to click away, so be it.
 
Once the user completes the required contact record information, we have a small problem with the user membership status. Since this is a brand new user (perhaps someone who just joined a member organization), we need about 48 hours to assign membership in Salesforce. As such, we’re hoping to provide a confirmation screen to each new user that each RA can control through Context that will say something like “Thank you for creating an account with us. If you are on staff at a member organization, we will confirm your membership status within 48 hours and contact you. If you’re interested in becoming a member, please contact us at ____.” We’ll let each RA craft the appropriate message. The important thing that this message displays only to nonmembers because we can envision a rather common case where a new staff person at a foundation expects to get a member rate for an event, but we don’t have him/her as a member in Salesforce yet. 
