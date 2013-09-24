Here are several guidelines when a creating new context (these are just from me so please feel free to add others):

1. Ask yourself what is this context for, what will it do, and where (what pages)?

2. Name it in the way that makes sense to you and others who’ll be looking at this context later. Use dashes or underscores.

3. Do not misspell words. Example: “resrouce-body-header”. Innocent spelling error, but once you misspelled the name, you can’t really change it. When I try to troubleshoot, I’ll search the page (Cntl F on Windows) and look for the word “resource” to find the appropriate context. It’ll take me forever to go through the whole context list to find the right one because “resource-body-header” won’t be picked up.

4. Tag – be very careful here as this field is case sensitive. If you’re trying to place a new context under the “Block placement” section, type it exactly the same way. I’ve seen many RAs make this mistake and it creates a whole new section (like “block placement”). These things can quickly get out of hand. Please don’t put anything into the Theme-specific section as it’s specific to ThinkShout and themers.

5. Description – here’s where you can get pretty descriptive if you want to be, but the point is to succinctly describe what this context actually does. Good example: “Places important documents block in the sidebar of About Page”. Pretty straight forward and can’t be misinterpreted. Confusing example: “Determines where nonmembers see related news”. The reason why I’m picking on this specific description because it’s not consistent with others and doesn’t really tell me what it does and where. I’d rather it say “places the Related News block into region X on pages Y for nonmember users”.

# CONTEXT Settings
* Name: This is the name for the context. You can’t use spaces or capital letters, which is annoying. Once you set the name, you can’t change it. Also annoying. It may be possible to clone a context and change the name that way, but I haven’t tried it.
* Tag: This helps organize your contexts. You might have grouping such as “Pages,” “Menus,” or “Test.”
* Description: A description. Helpful when multiple people are working on the site. This is very important since the name field doesn’t offer much information. This is where you can really explain how the context works.
* Require all conditions: Probably want to check this most of the time, just so you know you’re not firing your reactions on random pages.

## Conditions
This is your “if” statement.
* Context: You can fire a context based on another context. That requires some mental jujitsu and I wouldn’t really recommend it. It’s possible, but hard to keep track of and know exactly what’s going to happen.
* Menu: You can use menu to set a context based on where the user is on the site determined by the menu hierarchy. This is good for BEANs that you want to display section-wide.
* Taxonomy: Placed based on taxonomy. This is helpful. Similar to the contextual setting in the BEAN itself, but can be used with a little more focus.
* Theme: Probably won’t use this, but can apply a reaction globally based on theme.
* Path: Probably the most helpful and provides the most control. Places Beans on a specific page using its path. This can also be used with wildcards or exclusions.
* Sitewide Context: It’s everywhere!
* User Role: Display based on role permissions. This will probably get much more interesting once things are integrated. Bill has a good example on his homepage. Kristen asked about this, displaying blocks based on logged in/logged out status. This is one way you can control what BEANS/blocks appear for members and non-members.
* User Page: Also will explore more after integration, but this is a great way to beef up the User Dashboard and Registration Forms for events to point users toward resources or events that might be of use to them.
* Taxonomy Term:  This one’s a little weird, but basically it’s how to add Blocks/BEANS to a taxonomy term page. So if you’re on an event that is tagged Education and you click on the tag itself, you come to a page that has all the nodes tagged Education. This would allow you to put a block on that page. For example, if someone clicks through that Education tag, you might want a block encouraging them to join an Education listserve.
* Views: This is pretty advanced. I’d probably stay away from it. But it’s exactly what you think, if you’re in a certain view, you can add blocks there.

## Reactions
This is your “then” statement
* Blocks: This is what you’re going to use 99.999% of the time. You select what blocks (including BEANs) you want to appear and in what region.
* Breadcrumbs: Select what breadcrumbs to display. Don’t really think this is useful.
* Debug: I don’t know. Probably for developers.
* Delta: Here you can override your theme. This might be helpful when creating specialized micro-sites for a conference, for example. But be careful, this is for advanced users.
* Menu: You can change what menu appears where. I doubt we’ll use this much if at all. 
* Regions: You can disable regions on your site. This might be helpful if you want to change the look of the page.
* Theme Page and Theme HTML: More ways to override the look and feel of your site. I’d leave this to themers.