# Create Rules for Authenticated User Active Member Account Approval

In order to send emails specific to the user's account you approved (based on whether they are an authenticated user or active member), you can create 2 rules. The email to the authenticated user could say something like "you now have access to register for events but that's it" and the email for the active member users could tell them about all the member benefits they can access on the site. 
For the active member email rule:

1. go to config --> workflow --> rules

2. add new rule

3. Event = "after updating an existing user account"

4. first condition = "user has role(s)" --> select "active member"

5. add a second condition = "user has role(s)" --> select "active member" --> check the box next to "negate". when you save this condition will now say "NOT user has role(s)"

6. actions = send mail; for the "to" field enter [account:mail]; fill in other fields (from, subject, body)

For the authenticated user email:
1. go to config --> workflow --> rules

2. add new rule

3. Event = "after updating an existing user account"

4. first condition = "user has role(s)" --> select "authenticated user"

5. add a second condition = "user is blocked" --> check the box next to "negate". when you save this condition will now say "NOT user is blocked"

6. actions = send mail; for the "to" field enter [account:mail]; fill in other fields (from, subject, body)

# Redirect user after account is updated (password reset) to Edit Profile screen

When the user saves a new password they are redirected to the edit profile screen. This way users are prompted to update their profile info. To import this Rule to your site, follow the steps below.

1. go to Configuration > Workflows > Rules

2. Select "Import Rule"

3. Paste the following text into the import field and then click Import:

`{ "rules_password_reset_redirect" : { "LABEL" : "Password Reset Redirect", "PLUGIN" : "reaction rule", "REQUIRES" : [ "rules" ], "ON" : [ "user_update" ], "DO" : [ { "redirect" : { "url" : "user\/[account:uid]\/edit\/redhen_contact", "force" : 0 } } ] } }`

# User Entered Organization Edit

If you plan to erase the User Entered Org value after you evaluate what it says in that field, then you can use a rule that will check for data in that field before a user profile is saved and send an email to you. If you don’t erase the value from the user entered Org it would just send you an email every time they save their record and notify you what that value is. 

Below is the export of the rule to do this. Just go to Rules and choose import, then paste the following text.

`{ "rules_notify_of_org_update" : {`
    `"LABEL" : "Notify of Org Update",`
    `"PLUGIN" : "reaction rule",`
    `"REQUIRES" : [ "rules", "redhen_contact" ],`
    `"ON" : [ "redhen_contact_presave" ],`
    `"IF" : [`
      `{ "entity_has_field" : { "entity" : [ "redhen-contact" ], "field" : "field_organization_name" } },`
      `{ "NOT data_is_empty" : { "data" : [ "redhen-contact:field-organization-name" ] } }`
    `],`
    `"DO" : [`
      `{ "mail" : {`
          `"to" : "user@your.org",`
          `"subject" : "[redhen-contact:full-name] updated user profile with new Org update",`
          `"message" : "[redhen-contact:full-name] has update the User Updated Org name to [redhen-contact:field-organization-name].  Please update the associated record in Salesforce and remove this value when complete.\r\n\r\nYou\u0027re welcome for another automated email Denise!  - Bill",`
          `"language" : [ "" ]`
        `}`
      `}`
    `]`
  `}`
`}`