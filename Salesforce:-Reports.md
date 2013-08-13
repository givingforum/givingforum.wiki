This might be useful in getting you started: http://help.salesforce.com/HTViewHelpDoc?id=reports_builder_filtering.htm&language=en_US

# Tracking Individual Members in Reports

I am having difficulty tracking our individual members in reports. I have created a report for current members but am unable to get our individual member to show up. Currently we only have one and she is listed with her name as the contact name and also as their account name. When you click the account name it takes you to the contact page. 

Is there a way to get this person to pull in a membership report? I have her Contact Record Type as Individual member. I currently have a report that pulls every member but when I add her contact record type to the filter in the report it yields 0 results. 

From what I recall the one-to-one model automatically creates an account for the persons name if they don't have an organization as an account. Do I need to actually go in and create an account for her and not rely on what salesforce created?

...

Well, I seem to have figured it out. I needed to start with a "contacts & accounts" report and not just an account report. Then I had to use the filter logic 1 or 2. 

# Membership Report

I am hoping someone can help me with creating a report. Our membership person needs a report that lists each account that has not yet renewed their membership for 2013. I have no problem getting a report for those who have renewed but am having no success with the reverse. 

I have tried many different report scenarios but it still pulls the folks who have renewed. I tell it "does not contain" membership 2013 or "contains" the opportunity 2012 and "not" 2013. Still no luck.

DO - I would suggest that you think about creating opportunities for dues for all members at the beginning of the year (or your renewal cycle). This will definitely help with this particular issue you’re facing right now (and Nadia’s suggestion will work like a charm) but it will also help you see some basic information around what you’re project to receive vs what you’ve actually received etc. Very very basic figures but they are nice components for a dashboard and don’t require you to look in your accounting software.

DON’T DO - I think we probably aren’t doing this correctly. We only enter in the opportunity when we get the money and/or membership form. So all our members who haven’t renewed for 2013 are only in there for 2012. The problem is that it pulls ’12 and ’13 even when I filter.

I know I’m missing something in this process.

...

Try filtering on the date field or fields. Because you’re looking for orgs that have a dues opportunity but haven’t closed it (by paying) right?

So if closed date (or date received) is either empty or >today?

(Since the close date is a required field when you create opportunities you may have dated them all in advance?)

Have you tried asking it to give you any members with opportunities that have a status = “open”?

# Event Registration Report Type

A new report type has been created to allow Event registrations to show the Contact associated with that opportunity. 

To build custom reports with this report type, go to the Reports tab and select New. Under the Opportunities Folder, select “Accounts with Opportunities and Event Contacts.”

This report will just show opportunities that have an associated contact in the Event Contact field.

Note that this report presumes that all event registrations will be linked to a contact in this way.

