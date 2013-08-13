# Register a New User

We'll need the ability to add individual RA content for users when they click Register New Account. Each RA should explain what it is and what users will get. Since it's only asking for username (email) and password, it won't be enough. Please let me know where we can edit it as I can't see the login screen once I'm logged in already (which makes sense, of course).

My understanding is that all user accounts will be created via IMPak or Salesforce - and that we will be syncing that contact data back to the user accounts. Regardless of the workflow, we can't address this until we understand where we are headed in terms of CRM integration.

I'm kicking this to the "Backlog" b/c we can't address it currently. This is also part of the feature work that we've proposed to address hourly, once we sort out the contractual stuff - again, b/c the way that we move forward is entirely dependent upon how data is being synced (or not synced) with the two CRMs.

We'll need JR's input on this when we speak with them on Tuesday. We can update this ticket then. I'll kick it back to you in the interim. My take on this is consistent with what we discussed earlier -- we need to collect more information from users registering for an account and assign them a Dashboard User Role. These users need to be given information by each RA why they're opening this account and what are the benefits for doing so. In fact, they should be given a choice to call/email the regional.

If this is a legitimate member, then RAs can create a record in Salesforce and sync that record with the Drupal contact record. If it's a new user, then Dashboard User Role is created, contact record gets created and syncs to Salesforce, RAs act on it and any revisions to the record in Salesforce will sync back to Drupal.