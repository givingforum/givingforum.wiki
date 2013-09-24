In this area, you'll find information about how to add and edit sidebar content through the use of Blocks and Relevant Content BEANs.

# Context

Found under "Structure". What conditions make what content appear? What are the triggers that allow content to fire off a reaction to the sidebar? How do we generate take action menus depending on who we are and where we are?
i. Name ii. Tag iii. Description iv. Can be nested (OR and AND statements) v. Condition, typically on Path using wildcard * and exceptions ~ vi. Reaction, typically adding blocks to a page (actually the only way)
Check your regions to see potential impact. A reaction could include changing of theme – helpful for microsites
vii. Type (normal vs default) refers to where specs are stored

# Relevant Content Beans

Content=> Block => Add Block => Relevant Content Block
This is very simplified version of views
i. Display Options - Order on Any Date Option ii. Filtering Options 1. Exclude current Node – putting the current thing in the sidebar 2. On content or taxonomy iii. Create a context, or attach to an existing one

# Become a Sponsor Block

Rejecting this ticket b/c the wireframes do not so this field being presented in blocks that contain multiple images. This field is meant for display when this block content uses the "single image" View mode.

Providing a single Bean for managing single and multiple image content blocks is an enhancement over what we originally presented - which was for all of these images to be maintained via straight-up content management. While not perfect, the current solution exceeds the scope of this feature that we budgeted for.

For now, I think that it's reasonable to inform site administrators that they should not use this link field for blocks with multiple images. If they need more advanced layouts, they can do so themselves with the generic content block.

# Sticky at Top of Lists

"Sticky at top of lists" is a built-in Drupal function that allows a piece of content to stay at the top of a list regardless of other sorting options. However, on a customized Drupal solution like ours, sticky at top of lists don't always work. One known quirk in our system is that if you have nodes that are sticky but order a block by "created on" it won't respect the sticky content, but if you order the block on "any date option" it will work as expected.

# BEANS
The Relevant Content Bean essentially provides site administrators with a way to creating blocks that contain dynamically-filtered listings of nodes. Relevant Content Bean allows you to select the number of node results to display, apply filters to the list of returned nodes, change the display options for these nodes, and manage the sort order of your results.

## Display Options
* Node display: The number of nodes you want to display on the page.
* Order on: Created and updated are self-explanatory. Any date option leads to more options, this is where you can sort by dates specialized for each content type, such as the actual date of an event or the release date of a news item or the publication date of a report.
* If a piece of content has been marked as Sticky, it will appear at the top of the list. This is a carryover from older versions of Drupal. Think about if you had a typical blog in which you have a long page showing all your posts in reverse chronological order, but you have a blog post about a big event coming up and you want to highlight that. Then you’d select Sticky for that post so it always appears at the top of the page. The way we’re using Drupal, I don’t think you’ll use the Sticky option too much, but if you did, such as to highlight your most important resource in a BEAN so it’s always visible, you’d want to check this box so that the BEAN will respect that Sticky property.
* Node Order: Ascending (beginning with oldest and working to newest) or Descending (newest stuff first)

## Filter Options
Relevant Content Beans allow you to filter your listing of nodes by content type, taxonomy, and/or various date range options.

* Exclude Current Node: Probably always set this to yes. For example, if you’re on the event page for FOTH, you don’t want FOTH to appear in the list of other upcoming events.
* Filter on Content Type: Restrict the items displayed based on content type, based on the page the BEAN will be placed on (i.e. resources will display on resource pages, events will display on event pages) or specify which content types you want to display.
* Date Filter: You can narrow your results based on date options. Same options as the Order On field in the display options, plus one more, which is Date Greater Than.  This is a way to weed out older content or to indicate that you only want to show upcoming events or resources from a certain year. This thing is pretty smart so you can put in text to tell Drupal what you want such as “now, now +1 day, 12AM today, Monday next week.”
* Filer on Taxonomy: This one you’re going to use a lot. It’s how you create a list of nodes based on audience, topic, funding area, geography, resource type or event type. For example, a list of public policy resources or events.
* Term Depth: How deep do you want to go? For example, let’s say you have a Communications resources BEAN. You want it to pull External communications resources, but not social media. So the taxonomy hierarchy is Communications > External Communications > Social Media. In that case, you’d choose a term depth of 1. Remember that the first level of taxonomy is level zero. So far, I’ve mostly been leaving this as unlimited.
* Contextual: You can configure your bean to contextually filter nodes based upon the type and terms associated with a full-page node upon which your bean has been placed.
* This means that if you want a BEAN that shows a list of webinars on webinar pages and conferences on a conference page, then you only have to set it up once and Drupal will figure out what to display depending upon the page on which the BEAN is placed.
* OR for more granular control, choose no for filter contextually and define your own parameters.
* Link/Title – Such as “Read more.”

# Strategy Tips
* Think in larger chunks than one BEAN at a time. I’ve found that thinking more about Context based on pages, content types, or menu sections helps me organize my thoughts about what BEANs/blocks I’ll need in a particular area.
* I’ve found that BEAN content is most helpful on program/initiative pages, but for sections that are collections of resources, are BEANs not as easy to incorporate, other than as “additional resources” type beans.
* Here are a few examples of how the Forum is using BEANs:
* PolicyWorks Page – http://live.givingforum.gotpantheon.com/policyworks
* Contextual BEAN on Resource Page: http://live.givingforum.gotpantheon.com/resources/mcf-process-handling-media-calls
* Indiana Grantmakers has also played with BEANs as sidebar content extensively. Here are a few examples of what they’ve done.
* http://live.iga.gotpantheon.com/about 
* http://live.iga.gotpantheon.com/join
* Philanthropy New York is exploring stacking block content to create a column affect within the page, see an example at:
* http://live.pny.gotpantheon.com/skills-knowledge/get-involved.
* Michigan has been working on a branded Knowledge Center for its youth philanthropy program, moving content from their current Wordpress site to be a part of their main site. Bill has started laying out the page and is using the Beans to replicate the home page layout. He placed a clone of the home page marquee there and will load some more resources or events, etc. This follows Kirsten’s idea of working with stacked BEANs except that Bill has also added the marquee and logo to the top of the page.
* http://live.cmf.gotpantheon.com/youth

# Q&A from Emails:
_Is there a way to use a single BEAN on multiple pages that will pull events and news contextually?_

Yes, contextual filters. 

_Best practices when using beans (i.e. when to use content managed bean vs. relevant content bean vs. links in the page to resources)._

Use Content Managed Beans for static blocks such as images (ads), defined groups of links, etc. Relevant content beans should be used for dynamic content that will be updated automatically as you add new content to the site that fits the parameters of that bean. 

_What if you have a page with a lot of related resources/links (like we did in ImPak), what’s the best way to deal with these resources in Drupal? Do you create a bunch of within-text links for that page or a BEAN._

This is up to you and you’re probably going to have to play with it to figure out what you think looks best. I’ve been doing in-line links in the main content section for the most part, because those resources ARE the content of the section. If the connection is more tenuous, like a recommended resources “if you liked this, you might like that” kind of relationship, then a BEAN might be a better way to go.

_Placement of BEANs – on the right, in the middle of the page, so forth, and why you might want to place a BEAN in a particular portion of the page._

Again this is mostly personal preference and will vary depending on your layout. Generally speaking, the Forum is going to keep the sidebar first empty so that our content section will take up the first 2/3 of the page. We’ll then use sidebar second for BEAN content, and also include resources and events below the content area.

You want to think about general web practices in terms of where your eye is drawn to on the page. You don’t want to put your most important content buried or in a place where people are used to seeing/ignoring ads. 

_We want to categorize our resources by funding area and then use relevant BEANs to pull the resources to a BEAN on an appropriate page. So, how would you recommend handling this?_

This is possible. Add a Relevant Content BEAN and filter contextually by Funding Area. Place on the appropriate pages or content types. 

_BEAN training topic - adding context for logged in status vs. not logged in.  Idea: Add a block on the homepage that users see when they aren't logged in to encourage them to create a user account or log in if they already have credentials._
Yes, this is possible as discussed above. Michigan has explored this idea with a block on their homepage that displays differently for different user roles. You create this effect in Content by selecting the User Role condition.
