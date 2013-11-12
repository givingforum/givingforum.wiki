# Managing Taxonomy Terms
In Drupal each RA can manage their Taxonomy independently of each other.  While each RA is given a sample list to start from it is recommended that you try to use as much of the existing taxonomy structure as possible so documents that come from the Knowledgebase keep thier exisiting taxonomy and this cuts down on the required work to add them to your RA's reousreces.

## Adding New Terms
To add a new term to the taxonomy, 
1. Go to the Admin Menu > Structure > Taxonomy > {Taxonomy Vocabulary you want to edit} > Add Term
2. Enter the Name of the Taxonomy Term (this is what will appear on tagged nodes)
3. Enter a Description if you would like
4. Add the Relations only if this term is a sub/child-term of another taxonomy term
5. URL Path Settings, not neccesarry but from long/hypehnated terms you may want to override the default path settings
6. Save the new term

## Organizing the Taxonomy Terms
By default all terms should have the same weight and terms of the same weight are organized alphabetically
If you want to control the layout or sequence to be something other than an alphabetical list, you must do the following.
1. Go to the Admin Menu > Structure > Taxonomy > {click on the Taxonomy Vocabulary you want to edit}
2. This will take you to the list view of all Taxonomy Terms for the Vocabulary that you selected
3. By Default you can manually move the Taxonomy Terms using the arrow icons to the left of each Term.
If you want to control the weight value and organize the terms by wieght, choose "Show Row Weights" from the top right of the list.
4. Organize the Taxonomy Terms by dragging or by weight until they are in the desired order
5. Save changes to Taxonomy Term order

## Resetting Taxonomy Term Order
If you have made changes but would like to reset the list back to alphabetical order you can do that from the taxonomy term list.
1. Go to the Admin Menu > Structure > Taxonomy > {click on the Taxonomy Vocabulary you want to edit}
2. Scroll to the bottom of the list and choose the button "Reset to Alphabetical"
3. This will remove any modifications you made by dragging terms in a spcific order or if you manually adjusted a row weight.
4. Click Save when done.

## Setting Parent/Child Relationships
This can be done in 1 of two ways.  You can either manage this from the Taxonomy Terms List or from the edit screen of Child Taxonomy Term itself.  Because dragging terms in the Taxonomy Term List will affect row weights, it is best to edit the Child Taxonomy Term and set the Relations in the term itself so you don't make any accidental weight changes to the term.
1. Go to the Admin Menu > Structure > Taxonomy > {click on the Taxonomy Vocabulary you want to edit the terms of}
2. in the Taxonomy Term list, click the edit button to the right of the term you want to modify.
3. Scroll down to the Relations section of the term and set the Parent and if desired the weight for the term.
4. Save the changes.

