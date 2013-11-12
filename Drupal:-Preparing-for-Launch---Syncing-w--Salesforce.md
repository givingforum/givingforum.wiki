# Salesforce Prep
1.	Make sure the following are updated with the latest information and all records exist in the following records
a.	Organizations
b.	Contacts
c.	Org-Contact Affiliations
d.	Groups
e.	Groups-Contact Affiliations (not required but a good idea)
2.	All other records that go from Salesforce to Drupal and don’t sync, can be inserted later if you would like but the more complete Salesforce is the better.

# Creating the Link between SF and Drupal
1.	In the early instructions they told us we had to create an API user to setup the link, this is not necessary to create this additional user account.  
2.	You simply have to setup the app using your account if it has the System Admin permissions.  
3.	Then in Drupal you enter the keys for the app and then Drupal will prompt you to login, just login with the account that has System Admin permissions.  This connection will continue to work even if your account password and security token change (this link between the Drupal and SF doesn’t depend on this and why you don't need the API account)

# Mapping Drupal to Salesforce
1. Update the Mappings in Drupal
2. Pay close attention to what you are mapping and the Salesforce Record Type you are choosing.  They are very easy to select the wrong one and don’t accidentally hit save before you choose the record type (we think we did one of those by accident during mapping and it caused a minor issue that would have caused major problems if we had done that on the wrong object mapping).

# Getting Data Sync From Salesforce To Drupal
1.	Have Val ask Thinkshout to increase Sync Frequency and #of records per sync so syncing goes faster.
2.	Drupal will not pull in existing records by default, it only looks for new/modified records so you must do the following to update all of the records to get your records to sync to Drupal.  This is a time consuming processes and depending on your data can take hours/days to finish processing.
3.	**Import Organization(funder) Accounts**
	a.	Using Jitterbit, pull a list of all accounts from Salesforce.
	b.	Run an Update based on the Salesforce ID and 1 field to update every org record (we used the membership status field) and set to the same value that was already there
	c.	Manually run CRON in Drupal to kick off the sync and then repeat every 30 minutes or let CRON run automatically.
	d.	Wait for all  Org records to sync before proceeding
4.	**Import Contacts**
	a.	Using Jitterbit, pull a list of all contacts from Salesforce.
	b.	Run an Update based on the individual Salesforce ID and 1 field to create a modification/update to each record and set to the same value that was already there
	c.	Manually Run CRON or let CRON run automatically 
	d.	Wait for all individuals to sync before proceeding
5.	**Import Groups**
	a.	Using Jitterbit, pull a list of all Groups (committees/affinity groups) from Salesforce.
	b.	Run an Update based on the Salesforce ID and 1 field to update every org record (we used the membership status field) and set to the same value that was already there
	c.	Manually run CRON in Drupal to kick off the sync and then repeat every 30 minutes or let CRON run automatically.
	d.	Wait for all  Group records to sync before proceeding
6.	**Import Affiliations**
	a.	Using Jitterbit, pull a list of all affiliations (includes Org & Group affiliations)
	b.	Run an update based on the SF ID and then update 1 field to update all affiliations (recommend affiliation status) and set to the same value that was already there
	c.	Manually run CRON in Drupal to kick off the sync and then repeat every 30 minutes or let CRON run automatically.
	d.	Wait for all  Group records to sync before proceeding
7.	You can watch each of the sync processes by monitoring the CRON logs or by looking at REDHEN Orgs, Contacts and Affiliations/Relationships (you may need additional permissions to see Affiliations).
8.	Once everything is synchronized only new/updated records will sync so the time and frequency can be set back to default and the future changes/updates will be minor between Salesforce and Drupal
