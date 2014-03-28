The Chosen Module offers a clean way to display picklists.  As an admin you may choose which items you want to use Chosen and also the text that provides instructions to select a choice.

# Choose a picklist to use the Chosen Module #
When Creating Forms or Registration Types you may want to give a user some options to choose from. For these options you may decide you want to use Chosen during the setup of these items to make the user interface cleaner or make finding/searching for choices easier.

1. When managing fields, Either Add a new field with type list or edit an existing list field and use the widget type of select list.
2. In the Field's edit screen, look for a section labeled >CHOSEN and expand this section
3. Check the box for "Apply Chosen to this field"
4. Save your settings
5. This field will now appear with the chosen modules unique display

# Making lists appear using Chosen on items like Facets or Filters #
**This will require Forum Support permissions so please ask the forum for assistance with this change.**
This may be very useful if you have a list of filters or facets that appear in the sidebar and you want to replace the long list of choices with the Chosen modules display. There may be other places that you have drop down boxes and other choices that don't have the option or access to check a box to enable chosen and will need to use this method to enable it.

1. The first part can be done by any user.
2. Find the desired picklist on your website
3. Using the browser's developer mode, record the ID of the Element on the page (for example **_.views-widget-filter-field_topics_tid_**)
4. Now that we have the ID of the element we must tell Chosen to apply to this element on the page
5. These next steps require Forum Support permissions
6. Go to the Admin Menu and choose Configuration > User Interface > Chosen
7. Scroll down to the section labeled **Apply Chosen to the following elements**
8. If there are elements already in this box, you must put yours at the end and make sure you separate the new elements with commas.
9. Once you have inserted your comma and a space, enter the new value (for example **_.views-widget-filter-field_topics_tid_**), put a space then enter **select** to specify the select style Chosen box to have this list appear as.
10.  Assuming you have values already yours might look something like the following; we've added the last comma and forward to add our new value to the list of fields to use Chosen on.) `... .field-name-field-redhen-org-group select, .registration_information select, .views-widget-filter-field_topics_tid select`
11. Save Configuration
12. View page where ugly picklist was and it should now appear using the Chosen module select list.

# Changing the text in the Chosen Module's list box
**This will require Forum Support permissions so please ask the forum for assistance with this change.**
You might see something like the screenshot below and want to change the text that appears inside the boxes.

![Chosen text](https://camo.githubusercontent.com/e93f75837beafa78f6da7ae9cbefe461e579d593/68747470733a2f2f662e636c6f75642e6769746875622e636f6d2f6173736574732f343733323232382f313539343931312f30353838663138342d353265322d313165332d396263632d3165343361353964663430382e6a7067)

1. Go to the Admin Menu and choose Configuration > User Interface > Chosen
2. Scroll to the bottom of the settings
3. Enter the desired text that you want to appear in the chosen module boxes.