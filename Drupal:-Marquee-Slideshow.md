<h3>Managing the slideshow in the Marque</h3>

<p>After logging into the site as an site administrator, you can edit the slideshow by selecting 'edit' option in the settings icon, at the top right corner of the marque. This will open the admin edit page for the slideshow.</p>

<p>The slideshow can hold one or more image. (I am not sure if there is a technical limit). Practically most sites offer 3-6 slides.<p> 

<p>Information for each field: <br />
**Label** - this field is already populated. It is name used in admin view to identify this content.<br /> 
**View** - set to Default<br /> 
**Title** - not needed because there is no title displayed on the site for this block of content. <br /> <br /> 

**Slideshow speed** - you can set this number to control how long each image display, that is, how quickly the slideshow runs. It is measured in seconds. A higher number means each image is displayed longer.<br />  
**Animation Duration** - this controls how animation within an image runs. (We are not using it, so not completely sure how it works) <br /> <br /> 

The next section is the guts of the slideshow.<br /> 

Browse your computer to select an image for the slideshow. Select the UPLOAD button. <br /> 

Notes about images:<br /> 
* Image files must be less than 100 MB.<br /> 
* Allowed file types include png gif jpg jpeg.<br /> 
* The size of the image uploaded should match the dimensions used in your code (ask themer for specifics dimensions) to avoid distortion of the image.  If it does not match the dimensions of the image displayed will be changed and could render the image less than optimal (fuzzy, pixilated, etc.) <br /> <br /> 

**Slideshow caption**<br /> 
Enter the text you want to display with the image. You can style the text using the html and rich text options, similar to other content on the site.<br /> <br /> 

There are multiple image fields to add multiple images and captions associated with them. If you need more images, select the "Add another item" button at the bottom of the screen. <br /> <br />  

To change the order in which the images appear use the small dropdown to the right side of each caption area.  Give the lowest number to the image you want to appear first, and each subsequent image a higher number.<br /> <br />   

If you want to take an image out of the slideshow use the REMOVE button that appears next to it.<br /> <br />  
_____________________________________________________________________
(Not sure what text below refers to....? CSH note, 11.14.13)
# Additional Paragraph Breaks

The wysiwyg editor will always wrap the contents in a paragraph tag. This can cause trouble for themers. RAs can either customize a theme enhancement to remove the margin on p tags within the content area OR disable the wysiwyg editor for the content area captions and use plain text only. We've seen this problem particularly with the marquee slideshow.

The WYSIWYG editor adds an additional P tag at the end whenever you edit content on the page. This is just the way Drupal works. You can disable the rich text editor and delete the P tag and save if you want to avoid the additional P tag. However, whenever you go back to edit the node, you have to repeat this step again. You just have to click into the editor window (even if you don't actually edit anything) and extra P tag will be added to the end.