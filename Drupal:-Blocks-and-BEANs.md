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