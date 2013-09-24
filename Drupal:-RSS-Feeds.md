General RSS feed in the footer doesn’t seem to be working. It doesn't lead me to a page where I can add the RSS feed to Google Reader, Outlook, etc.

How can users subscribe to RSS fees for certain sections? For example, if someone wants to subscribe to our News page or Public Policy page, should there be an RSS icon at the bottom of each page?
Should use News RSS feed.

Update follow link for rss from: news/rss.xml to: news/all/%2A/rss.xml

Lets talk about this, Sean. I need to explain how this works to RAs. I don't see any difference on the current sites, but perhaps it will be reflected once they're rebuilt with the new code. Seeing how I can build views for each site to insert this RSS icon on any given page would be great -- that's training. The goal is to configure feeds and allow users to subscribe to them via their RSS readers. We also want to let them follow a tag via the dashboard (example - anything tagged with "corporate philanthropy" can become a feed and be visible on the dashboard... or...user clicks on tags he/she follows and the list is built on the fly. I believe we can already do that, though formatting needs to be better as events, resources, and pages snow up differently)

Because there wasn't consensus on how folks would use the news/blog feature, we kept things simple to start. There is just one landing page for the news feed and a single RSS feed showing all news posts. This feed is linked in the footer.

If you want to create more granular feeds, that's totally doable with Views. We can train you up on that!

# How do I configure the RSS link? It just gives me a page of code at the moment. 

I really don’t get how RSS works on our sites yet. Copying Dan here as he may know more. We have some old tickets for ThinkShout on this, but there are definite changes and training that will required for this. We never touched on it before.

RSS link on the homepage is really just for the News content type. Each taxonomy tag also has its own associated RSS feed, so if your member wanted to use RSS to find out whenever you post something new for Community Foundations, say, they could subscribe to that RSS feed.

These feeds do work, but they’re not set up to be very user friendly. You’re right that when you click through you just see all the coding for the XML feed. If you were to copy the URL and add it to an RSS reader like Feedly, it finds the feed and works just fine. It’d be great if clicking on the RSS icon instead lead you to a page that asked you what service you’d like to add the RSS feed to. I’m not sure how to set that up so that is a question for ThinkShout.

One other thing to note here, when we’ve talked to Sean about RSS before, he did mention that you can configure RSS feeds through Views. I’ve never looked into it, but if we get training on Views we might be able to kill two birds with one stone here. Or maybe themers could help?
