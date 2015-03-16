As a site administrator, you should monitor your error log on the site for anything that has a red X. 

Go to /admin/reports/dblog to filter messages and select Severity of “Error”. You’ll likely see a bunch. They’re not very informative, but you may see that they’re triggered by the field validation error. That tells you that there’s a mismatch between Salesforce and Drupal, and data can’t sync.

If that's the case, take a look at the queue at /admin/config/system/queue-ui. This tells us that a bunch of records can’t get to Drupal from Salesforce. Click on Inspect, and then View next to the first one in the queue (that’s the one that’s holding things up). Once you correct the problem, others can flow automatically on cron…OR…it’ll be stuck again and then you can review another record at the top that’s causing the problem.

The first one in the queue now gives you a little more information than the error log. You can see which record in Salesforce is causing it, though you can’t see what the actual problem is (at least not yet). 

Look at the record in Salesforce and try to figure out where the issue is. It could very well be mismatched fields. You can find all of the fields at /admin/structure/redhen/org_types/manage/funder/fields.