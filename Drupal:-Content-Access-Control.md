### Managing Content Access Controls/Permissions

Access Control/Permissions for Content on the site can be managed in two ways and work independently of each other.  This allows you to flag content for members vs. non-members or setup access based on Group Affiliation.

### Member/Non-Member 
The “Private” flag on News, Events, and Resources is how you enable or disable restrictions based on a users .  If checked, only users with the “Active Member” role (users affiliated with a current member in Salesforce) will be allowed to access the full content of that node,  non-members (authenticated users role) and the public (anonymous user role) will not be able to access the full contents of the Node.  Users without access will only be able to see the teaser details.

### Group Membership (Committee or Affinity Group)
Access to Group Content does not rely on a user’s membership status or the Drupal Role for access of this content.  Only the affiliation with the Group is used for access control.  Once you create a “current” affiliation between a User and a Group in Salesforce, that affiliation is synchronized to Drupal and that affiliation is used to control access to Group Content.

Then the user’s dashboard will reflect this a change and they will be able to access the content controlled by the group

### Using both membership and group access controls
You can use both but, but in most cases this would not be recommended.  This will restrict access to only individuals that are both Members of the RA and currently affiliated with the Group to view the content, eliminating access for non-members that do participate on the group. 

### Editing Access Denied Messages
You can edit "Access Denied" messages at /admin/config/access-messages.