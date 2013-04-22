# Top Right Corner Link (last) Turns into a Button

http://live.iga.gotpantheon.com/ - the link YPII in the top right corner turns into a button in a non-logged in state. When you're logged in, then the Logout link becomes the button.

Training Issue: Whatever the last link is going to be styled as a button. Order of menu items added should be updated.

# Mega Menus

We were also testing the content box in the chunky menu and it isn’t holding on the right hand of the section. It started out on the right but after adding additional categories/sub-categories, it ended up somewhere in the middle. Seems like additional theming needs to be done. If you look at the wireframes, it doesn’t look like it should be expanding to the right when additional content is added. It seems that the content should expand a certain width, but then go down into additional rows.

Went to Appearance/Settings and clicked on Chunky theme - got this error:

Deprecated function: Call-time pass-by-reference has been deprecated in system_theme_settings() (line 577 of /srv/bindings/25e6ce54e6c645d2a1724873d342635e/code/modules/system/system.admin.inc).

I fixed an issue with the menu text when four columns are present.

As for the larger menus - correct if I'm wrong, but I believe we decided to go with a maximum of four side-by-side columns. If that's still the case then it's a training issue.

Please advise on the best way to proceed here. Limiting to only 4 columns (wasn't sure we agreed on this) probably wouldn't work as it's too limiting. However, giving a more reasonable fixed number may do the trick (no more than 6?). If that's not possible, then we need to agree on the number that will work out of the box and then each RA should be able to increase that number and style individually (as long as they're not prevented from doing so). Thanks.

Works as designed.

For the menus, the menu in question looks to have about 7 columns, and I believe only three columns are supported.

# Show as Expanded

ThinkShout shipped our distribution with the default Drupal menu and no tailored menu blocks. The functionality that you’re after (and all of us, I’m sure) is actually available in the menu block which needs to be created on each site. This is usually done during theming unless site admins know what they’re doing (we’re not there yet).

It is important to complete your navigation in the main menu, as you’ve done already. I’d suggest that we let themers create a menu block and tell them to only display children links and not grandchildren.
It’s not complicated to create a menu block and set it to display the main menu. Once you do that, there are settings telling Drupal to display what you need. Alternatively, if we do that instead of themers (and I certainly tried) things display funky on the homepage and interior pages (where main menu shows by default too). It makes sense since its not themed yet, so I’d just keep doing what you’re doing. It’s critically important to create your main menu for obvious reasons, but also necessary for themers before creating a menu block.
