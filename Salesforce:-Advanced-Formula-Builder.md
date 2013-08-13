I would recommend always using the “advanced formula builder” (click on “advanced formula” tab) because you can look up all the API field names directly from SF. 

Quotation marks should be the straight kind, not curly. You will probably need to retype them wherever they appear in the formula.

### Example of Advanaced Formula Builder for Adding a "Middle Name" Field

It also doesnt look like the basic package includes a middle name or middle initial field. this is what i have done here at ABAG. 

* created a “middle name” field. i placed it directly below the standard SF name field
* create a custom field (field type=formula) that concatenates the first name + middle name/initial + last name. this is the field is use for mail merges, contact lists etc. 

my formula is an IF statement that looks like this.

`IF(
Middle_Name__c = ””, 
(FirstName & ” ” & LastName), 
(FirstName & ” ” & Middle_Name__c & ” ” & LastName))`
 
If the middle name field is BLANK that it concatenates the first name and last name (Janet Smith), otherwise it concatenates the first name and middle name and last name (Janet Miller Smith).
You will need to replace the Middle name field with whatever you call your field. since the first name and last name fields are standard you could copy those directly. 
