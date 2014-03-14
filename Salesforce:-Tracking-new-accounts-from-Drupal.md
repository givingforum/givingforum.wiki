Thanks to Charlotte Anheier for sharing this information.

Step one: First create a new email template: Go to set up --> email templates --> new --> add whatever you want on the email and include Updated Account: {!Account.Name} --> test/save 

http://awesomescreenshot.com/02e2hd4z1e 

Step two: Create new email alert: go to workflow rules --> email alerts --> new --> add from email (“current users email”) and recipients.

http://awesomescreenshot.com/0ed2hd4u8a 

Step three: Go to workflow rules --> new --> object = account; evaluation criteria = when a record is created --> 

rule criteria: (Account: Created ByEQUALSAPI User) AND (Account: Created DateEQUALSTODAY)

Workflow actions = email alert --> select the one you created in step 2. 

http://awesomescreenshot.com/09d2hd5607 
