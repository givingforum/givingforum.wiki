To pull the full 18 digit unique ID for a record type, you can query Salesforce using Jitterbit and export a handy CSV file for reference. Many of your data import jobs (especially when inserting brand new records) will require the Record Type ID.

1.	Open Jitterbit
2.	New Query
3.	On Object Selection Screen, select "Record Type"
4.	Select the fields you want to export - I would suggest ID, Description, Name, SObjectType, IsActive
5.	Finish extracting the Query

If you are adding new Record Types, you will need to refresh this export. You could schedule a job in Jitterbit to run this query every month, for example.
