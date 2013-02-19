By nature of being included in the package the Drupal integrated fields can’t be deleted so they will always be there to capture data. 

Picklist field values are editable, but users will need to manually keep up-to-date the picklist field in Salesforce and the corresponding picklist field in Drupal. If the values don't match then the data is stored, but isn't editable in Drupal since the new value isn't in the allowed list.

If a picklist value from SF that doesn't existing in Drupal yet is pulled down into drupal it will be stored and viewable in the "view" mode of the entity it is on. It will not be viewable OR editable in the edit form for that entity.

As an example - an RA adds "Special projects" as an option in the mailing lists field. They do NOT add it in Drupal, yet. In SF they edit a contact and select "Special projects" as one of the lists they are interested in. That contact is then synced to Drupal. When that user logs in and views their own profile they see they are interested in the "Special projects" list. When they edit their profile, however, it's no longer an option. When they save their profile it's then removed from the lists they are interested in (since it isn't allowed value) and that record is pushed back up to SF. That contact is no longer subscribed to that list.

If the allowed values are updated in Drupal before the user logs in, everything will work as expected.