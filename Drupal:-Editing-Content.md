In this area, you'll find out how to edit content such as pages & nodes, events, and menus. You will need to be logged into your Drupal site to edit content and will need sufficient permissions.
# Primary Content (nodes, pages)

### Step 1: Find the page you want to edit (there are a couple of ways to do this)
Option A: Go to the page on your website, then click the edit button. 

Option B: Click on "Content" in the black menu bar at the top of the page (select the first choice "content" at the very top, not in the drop-down). This will provide you with a list of all content on your site. The list can be a bit overwhelming so filtering or sorting the list will make it more manageable. You can filter content by type and status using the drop-downs at the top. You can sort by title, type, status and updated by clicking on these fields.

***

### Step 2: Edit your content (when editing content you will see these options):

TITLE - You can edit the title after creating it. Note that if your page is also used in a menu link, you will need to go to menu settings to update the menu link title if you want both titles to be the same. There might be some cases where you want the menu link title to be slightly shorter than the page title.

TEASER IMAGE - Upload an image that will be displayed in the full teaser view of the content. This means it will show in blocks or search results when you have selected to display the full teaser view. 

EDIT SUMMARY - Leave blank to use trimmed value of full text as the summary. This is usually the first 255 characters of the full text. Enter other text if you don't want it to auto pull the trimmed value of text.

TEXT FORMATS (3 options) -
This controls what level of HTML is allowed. We have this feature so that if you want staff admins to be able to do Full HTML but staff members to only use certain types of HTML, you can control that. 

* Full HTML - Web page addresses and emails turn into links automatically. Lines and paragraphs break automatically. 

* Filtered HTML - Some HTML tags allowed here. Web page addresses and emails turn into links automatically. Lines and paragraphs break automatically.

* Plain Text - No HTML tags allowed. Web page addresses and email addresses turn to links automatically. Lines and paragraphs break automatically. Important note: if you are copying and pasting content from another program, paste text into the HTML editor in Plain Text mode and then switch into Full HTML mode to format. By doing this, you prevent junk code from being pulled in and overriding your CSS and theming. 

DISABLING RICH TEXT TO EMBED VIDEOS & OTHER CODE - You need to switch to disable rich text when you are embedding videos and other code. You can't embed iframes or javascript snippets directly into the WYSIWYG editor window, as the WYSIWYG will treat those snippets as text, rather than HMTL/Javascript markup. To embed a video or other snippet, you need to first click "disable rich text" below the WYSIWYG editor text area. This will disable the WYSIWYG editor and allow you to enter HTML/Javascript markup directly. 

**WSYWIG Editor**

***
The WYSIWYG Editor is an interface allowing you to create the content of a page in a simple, user friendly environment. This means that users with no knowledge of HTML will still be able to create and edit the contents of a page within the WYSIWYG Editor. The buttons provided in the WYSIWYG Editor's tool bar allow you to format the content, including the addition of images, hyperlinks and tables. 
WSYWIG stands for What You See is What You Get. This is the default editor that appears when you are editing a page. You should be familiar with most of the editing functions in the WSYWIG as you will have used them in your email program or in Word before, so we won't go into full detail about all the options included. However, we have listed the editing functions available in the WSYWIG for your reference with a few that have notes.

BODY - When you are editing using the WSYWIG editor, the changes will occur in the BODY field (the main content of your page). You will add and edit content to the body. 

COPYING & PASTING TEXT - **Please do not copy and paste from Word or another site into your Drupal HTML Editor.** When you do that, there is a bunch of junk code that is pulled in as well, overriding your CSS and theming. Instead, paste text into the HTML editor in Plain Text mode and then switch into Full HTML mode to format. Alternatively, you can first paste your text into a text only program like Notepad to strip out formatting inherited from other sources. You can also simply type your content/edits into the body.

BOLD

ITALICIZE

UNDERLINE

STRIKETHROUGH

ALIGN LEFT

CENTER

ALIGN RIGHT

JUSTIFY

CREATE BULLETED LISTS

CREATE NUMBERED LISTS

INCREASE INDENT

DECREASE INDENT

UNLINK

INSERT ANCHORS -
     Anchors can be used if you are planning to create within page links (e.g. a link from something at the top of the page to something that appears farther down the page). Anchors are generally used when you create pages with considerable amounts of text. For example, you might make an index at the top of the page linking to the anchors that have been added to key places in the text that follows. To insert an anchor, find the text you want to link to, highlight it, then click on the anchor icon on the editor (looks like a flag), and name your anchor. Then go to the top of the page and click on LINKIT and select anchor and insert #anchorname.

INSERT IMAGES - It is recommended that you resize the image before uploading it to your website. To upload an image, click on the picture icon in the WSYWIG editor. You'll also notice that there is a small lock icon. The lock is supposed to be closed to maintain the image proportions if you are modifying an image size after uploading it. Even though this feature is available, I don't recommend using it. We have experienced problems with the images appearing distorted after resizing them with the lock closed. 

INSERT BLOCK QUOTES

INSERT HORIZONTAL LINE

CUT 

COPY

REMOVE FORMAT

SELECT PARAGRAPH FORMATS

SELECT FONT SIZES

INSERT TABLES - You might need to have theming done for your tables to display properly.

CREATE LINKS USING LINKIT - It is recommended that you use the relative link path when linking to other items within your site. For example, use node/270 or /membership instead of https://www.inphilanthropy.org/membership. When linking to a website outside of your organization, it is a best practice to have that link open in a blank window. To do this, select attributes and then pick New Window from the drop-down menu. 

WEBINARS - There are several webinars that related to content editing. To browse through past webinars, go to this link https://github.com/givingforum/givingforum/wiki/Webinars:-Drupal:-Training and this link https://github.com/givingforum/givingforum/wiki/Webinars:-Drupal:-Demos

# Menus

To edit menus, follow these instructions:

* Structure=>Menu=>List Links=>Edit
* Drag and drop to change the order of menu items
* Or edit to add to or update existing menus.

There is a separate section in this wiki dedicated to menus that contains more details. See - https://github.com/givingforum/givingforum/wiki/Drupal:-Menus

# Events

To create an event, follow these instructions:

* Store=>Products=>Add a product=>Create Registration (enter information about event product and save)
* Then go to Content=>Add Content=>Event(under registration, select the event product you created. Save.

There is a separate section in this wiki dedicated to events that contains more details. See - https://github.com/givingforum/givingforum/wiki/Drupal:-Events

# Resources

To create a resource, follow these instructions:

* Content=>Add Content=>Resource

Sometimes it is useful to add several files to one resources instead of several resources for each file. For example, IPA decided to place all of the 2013 Salary and Benefits Reports under a single resource as seen here - https://www.inphilanthropy.org/resources/2013-salary-benefits-reports 

# Password protecting content for members or committees/groups
* Click the "Private" checkbox if you only want active members to have the ability to access a particular page/node, resource, event, etc. Leave unchecked if you want the content to be available to the public.
* Click in the "Group" box to select a group/committee to restrict access to that particular group. For example, you could post board documents as a resource and then restrict resources to the board group. The groups content displays under My Account/Recent Group content in the right column.

# Known Quirks

If you don't enter summary text and the teaser pulls from the body, if the first part of the body text includes a period that is not the end of a sentence (for example, "William T. Grant Foundation"), the system thinks this period is the end of the sentence and will cut the teaser off there.  

If you do not enter summary text and the first few lines of text are in italics or bold, you may find that suddenly the whole page on which the summary is featured through a View or a BEAN is in italics or bold. This is because the closing tag did not pull through to the summary field. Simply add text to the summary field to avoid this problem.