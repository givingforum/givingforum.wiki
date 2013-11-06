Drupal CMS

Code vs. Configuration vs. Data (Features)

Drupal Core, Contributed modules/themes, Custom modules / themes

content and data

1.	Entity
a.	Nodes (a page, an event, a blog post)
b.	Beans (Block Entities As Nodes)- a particular kind of editable block (sidebar content)
c.	Taxonomies
d.	Users

2.	Fields & Properties
a.	Node / Block Title
b.	Path alias(es)
c.	Publication status, sticky, promoted

3.	Blocks vs. Beans

4.	Menus – can link to any node, MegaMenus is implemented
a.	Menu Title
b.	Menu Link
c.	Types
d.	Main
e.	Header (Secondary)
f.	Footer

5.	Display
a.	View Modes – ways of arranging content
i.	have automatic logic (e.g. teaser => full page)
ii.	are customizable
b.	Themes
i.	Mobily
ii.	Chunky
iii.	Classic
c.	 Deltas
i.	CSS is managed in code
ii.	Logo is managed in configuration
iii.	Small changes 
d.	Contexts -  triggers and actions
Additional way of managing subsites

6.	Roles and Permissions
a.	Anonymous
b.	Logged in
i.	Member
ii.	Staff
iii.	Developer, etc.
c.	Group-based (e.g. committees) is custom (pending)

7.	Relative vs. Absolute URLs

http://www.youtube.com/watch?v=hWeqM5f2Aj4

# Distribution Infrastructure

In this area, you'll find information about how the distribution is set up, what vendors work on each component, and how new code is pushed to the sites for testing.

# Distribution Infrastructure

1.	dev.ncg.gotpantheon.com
2.	test.ncg.gotpantheon.com
3.	live.ncg.gotpantheon.com

# where things live

Pantheon: Drupal Core
ThinkShout: drupal/profiles/givingforum_dev
NCG: drupal/sites/default/files
NCG & Its Other Developers: drupal/sites/all

# Features Overview

1.	Sites are built from the base theme Omega
a.	Then created as Giving Forum, then
i.	Mobily (responsive)
ii.	Classic (media queries, quasi-responsive)
iii.	Chunky
b.	Grandchildren can be further customized, and can have a different theme then the parent
2.	Node content types
a.	Event
b.	News (e.g. blog posts)
c.	Page (evergreen pages)
d.	Resource (knowledgebase assets)
e.	Webform
3.	Block (Bean) content and placement with Context
a.	Content-Managed Block (any html)
b.	Marquee – Chunky: these handle slide shows differently
c.	Marquee – Classy
d.	Marquee – Mobily
e.	Mega 
f.	Relevant Content Block
4.	Resource Library and the Knowledgebase
5.	Event registrations
a.	Are an entity you can add fields to
b.	Are live for free programs
c.	Next step: paid registrations
6.	Users, roles and permissions
a.	Anonymous
b.	Authenticated
c.	Active Member
d.	Staff (content creators)
e.	Staff Admin
f.	Forum Support
g.	Drupal Account Number One
h.	Password management (onepassword.com) 