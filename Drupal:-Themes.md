Sites are built from the base theme Omega then created as Giving Forum themes. Themes shipping with the distrobution include:

* Mobily (responsive)
* Classic (media queries, quasi-responsive)
* Chunky (Mega Menus, grandchildren menu items can be further customized, and can have a different theme then the parent)

# Organization Logo

ORG logo doesn’t change on homepage when using custom file - in the themes there is a place to change the company logo and upload your own. Bill in Michigan used this to upload their CMF logo. There is also a simple CSS window that you can use and this behaves the same way. It appears that the home age is hard coded with some specific elements but the sub-pages all use the custom image and css. See test.cmf.gotpantheon.com

This actually reiterates an important training issue - as this is a feature rather than a bug. Let me explain:

The uploaded logo as well as the inline CSS added through the theme settings screen are examples of theme configuration managed with the "Delta" module. Each of the themes has default settings that you can override - as you have. Those settings will apply to all pages by default. What the Delta module allows you to do is create variations on those theme settings - which can then be fired on different parts of the site via the Context module.

This combination of Delta and Context is what will allow you to create sub-sites in the future. This combination is also what allows us to change the widths of the columns on the homepage layouts from what they are on internal pages.

Admittedly, in your simple use case, this creates an additional step for managing the logo - as you have to set the path to the logo (or upload it) twice - once for the homepage and again for interior pages. But the flexibility of the solution justifies a bit more initial setup.

To edit the "Deltas", click "Appearance" in the admin menu at the top of the screen. You'll see a tab that's called "Delta." Give it a shot and let me know if you have any questions.

# Switching Themes

Testing this site - http://test.iga.gotpantheon.com. Set Chunky as default. Classy marquee still shows up. Going to Content / Theme specific and don't see where I can disable the Classy marquee in order to assign Chunky. If I still assign Chunky, then two of them show up and the whole page looks really broken. Shouldn't making any theme default change the marquee to the default one within that theme? Then, if any RA wants to change it to another marquee, they can do so manually.

We thought through that option, however, it would add 2 extra Context exports, increasing the amount of code in the distribution to cover a use case that is only really applicable during testing. IMHO, it's not worth the added complexity and the possibility of confusion. Setting up a new theme will require a small number of steps: Selecting a theme, swapping marquees, setting some theme variables.

Moreover, the benefit of using the Bean module and Context for managing homepage marquees is that site administrators can create and maintain multiple marquees per theme - switching them out seasonally, or just before major events, or after major press releases. These marquees will change over time, which again is a reason to cut down on the number of Contexts that ship with the initial distribution.

# Chunky

## Chunky Footer Links

Primary links should be replicated in the footer area of the Chunky theme

See Chunky home on the wireframes - http://wires.givingforum.thinkshoutlabs.com/ - for how primary links are displayed in the footer.

Sorry for not communicating this more clearly. We left these links out of the footer by default, b/c we weren't sure if all RAs would want to use them the same way. With training, an RA can add them in currently, and choose the business logic for what/how/which links to display.

Do you want us to be prescriptive about this? In otherwords, should we code these links in or let it continue to be a content management task?

As long as we know how to content manage those links, we should be ok adding them manually. Let's pencil it in for future training sessions so I and/or Tech Group can learn and show others