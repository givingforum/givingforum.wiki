How to Set Up an Email Alert for New Accounts Registered 

1. go /admin/config/workflow/rules
2. click "add new rule"
3. add Name
4. under "react on event" scroll all the way down where it says User and then select "After saving a new user account" 
5. save
6. Now you will see an "actions" item - click "add action"
7. under "select an action to add" scroll to where it says "System" and select "send mail" 
8. Now you enter an email address (for where this email should be sent); then add a subject like ("new account registered"). Here is what I put in the body of the email so you can easily click on the new user's profile and also get straight to the edit screen where you can make their account active:

Account application submitted: [account:url] (this goes to user profile)

Date:[account:created]

Current Account Status: [account:status]

Update Status and Roles: [account:edit-url] (this goes to where you can make the account active)

9. enter a "from" email address and save
