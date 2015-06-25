The Knowledgebase (KB) is a shared resource archive for grantmakers provided by regional associations. Resources provided include documents, links, reports, sample materials, job postings and more that are fully indexed and easily searchable.

# Contributing Resources to the Knowledgebase

When adding resources to your site, there is only one additional step to contribute that resource to the collective Knowledgebase. As usual, you'd create your resource by going to Content > Add Content > Resource and fill in the fields for title, summary, body, attachments, external links, and taxonomy as necessary. You'll notice the edit page offers two checkbox options.

1. Share with Knowledgebase - When creating a new resource, the default will be “not to share.” If you want to share a resource with the Knowledgebase, simply check this box.

2. Reviewed - If a resource was created via the Knowledgebase, check this box to indicate that the resource has been reviewed. More on that below.

Save your resource as you normally would. This will add your resource to your site's special KB RSS feed, which is imported into the Forum's central hub. The resource will then be reviewed by Forum staff, in consultation with subject matter experts if needed, and if approved, it will then be added to the Forum's KB RSS feed and pushed out to all participating regional associations.

PLEASE NOTE: Once a resource has been added to the KB feed, any changes to the new copy of the resource on the importing site will not be overridden by changes to the resource on the originating site. Likewise, if the resource is deleted on the originating site, that won't affect the resource on the site(s) that have imported it. 

All KB created nodes and attachments will be indexed on each site and appear in search results and BEANs. 

# Importing Resources from the Knowledgebase

You will see the feed of imported Knowledgebase resources under Content > Knowledgebase Management. This will display a list of all resource nodes available through the Knowledgebase. You can filter the list by:

* Published - Yes/No, whether or not the node is currently published on your site
* Shared - Yes/No, have you shared this node with the Knowledgebase?
* Reviewed - Yes/No, has this node been reviewed by a site administrator to determine if it should be published on the site?

Below the filters you can see the full listing of content with details, including the originating regional association and if the item is new or updated.

Site administrators will click into each item individually to decide whether or not to publish it on their site. Publishing the node will make it live on your site. If you wish, you can make changes to the node, including text, images, and taxonomy, without affecting other regional associations.

If you decide you do not want a resource to appear on your site, simply mark it as reviewed but leave it **unpublished**. **Do not delete the node**, as it will re-import the next time the feed updates. Drupal only knows if it's imported something in the past if it has a copy of it now. The feed updates roughly every 30 minutes, though this can be adjusted (see below).

## Getting Set Up on the Knowledgebase

When you're ready to hook your site into the Knowledgebase, please contact Dan Brady for the link for the Knowledgebase RSS feed.

RAs should add this feed to their own test sites by visiting http://www.yourregionalassociationdomain.org/import.

Please note that there is no link in the admin interface to get to the Import page. You must type in the URL.

You should also send the RSS feed link from your regional association's site to Dan so that resources you contribute can be added to the KB feed. You can find this link under Content > Resource Feed.
 
## KB Items in Search Results  

The search will pick up resources that are both from the shared KB and exclusive to each RA's site. 

We’ve talked about creating an icon that indicates when a resource is a KB resources through theming, which can then be turned on or off as a RA desires.

## KB Workflow

The Forum will manage the Knowledgebase for the Network. Each week, Forum staff will review, edit, and publish new items to the KB feed. Because taxonomy differs across all sites, we will strip the taxonomy before adding resources to the feed. Forum staff will send a weekly email to KM Partners highlighting new additions to the Knowledgebase and offering suggested taxonomy. This preserves the flexibility of each RA’s taxonomy, while still providing guidance from the original source.

Each RA will then review the new KB items in the feed on their own sites and decide whether or not to publish the resources. If an RA does not what to publish the resource, do not delete the item, but instead just leave it as unpublished. If you delete an item, it will be reimported the next time the feed pulls.

When considering things to check for, please note that there is currently no common system for formatting external link names and files names. Forum staff will do their best to standardize these elements with your input. Teaser Images from the origin site will import with each resource. Not all sites employ teaser images, so be sure to delete or augement teaser images as your see fit before publishing to your site.

The “post date” of the resources will always be the date that is was imported from the feed, rather than the data it was originally created. While this unfortunately obscures the resources’ production date, it does make it easier to review the imported resources in batches.

You can control how often the feed pulls by going to admin/structure/feeds clicking into the Resource feed and clicking on Settings under Basic Settings. By default, it checks every 30 minutes. We’re currently unsure what kind of performance hit we’ll take once everything is up and running, but if RAs only plan to approve things once a week, they can re-set it so the feed pulls less often.

## BEANs and Unpublished Knowledgebase Resources

In the relevant content bean module, there was originally no ability to filter out unpublished nodes, but a patch was included in the 2.7.0 version of the Drupal distro to add an option to relevant content beans to filter on published status. For the update to take effect on existing beans, you'll need to re-save them after this update rolls out.

## KB Items without Summaries and Imported Taxonomy for Submission During Testing

Unfortunately during testing of the Knowledgebase, we discovered that the summary field was not pulling through the feed. The original items added to the KB by the Forum (200 or so) will appear without a summary. You will need to add the summary field manually for these items.

Additionally, some items may have come through the feed with taxonomy attached. The system should only pull taxonomy terms that are already a part of your existing taxonomy and not create new terms. Feel free to delete or change these terms as you see fit.

These issues have been resolved and should not affect future contributions to the Knowledgebase.

# Future Enhancements

* Give RAs the option to show display the Origin field, which reveals which RA originally contributed the resource.
* Currently the Member Directory pulls related content based on the Related Organization field. Would we want to add KB items to the Member Directory’s related content based on the Origin field as well if possible?
* We’ve talked about creating an icon that indicates when a resource is a KB resources through theming, which can then be turned on or off as a RA desires.