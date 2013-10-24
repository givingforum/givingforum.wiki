When adding resources to an RA site, there is only one additional step to contribute that resource to the collective Knowledgebase. As usual, you'd create your resource by going to Content > Add Content > Resource and filling in the fields for title, summary, body, attachments, external links, and taxonomy as necessary. You'll notice the edit page offers three options.

1. Share with Knowledgebase - When creating a new resource, the default will be “not to share.” If you want to share a resource with the Knowledgebase, simply check this box.

2. Reviewed - This resource was created via the Knowledgebase. Check this box to indicate that the resource has been reviewed. More on that below.

3. Private - If checked, this content will only be visible to users with active memberships.

Save your resource as you normally would. This will add your resource to your site's special KB RSS feed, which is imported into the Forum's central hub. The resource will then be reviewed by Forum staff, in consultation with subject matter experts if needed, and if approved, it will then be added to the Forum's KB RSS feed and pushed out to all regional associations.


 
Once a resource has been imported by another RA (or the Forum), any changes to the new copy of the resource on the importing site will not be overridden by changes to the resource on the originating site. Likewise, if the resource is deleted on the originating site, that won't affect the resource on the site(s) that have imported it. 

We will copy over the files from the originating site to the importer site so that we can index the content of the file attachments on the importer's site.
 
Here's how the import process works:
 
* The content editor for the originating site sets the "share resource" flag, which adds the resource to the originating site's "resource feed."
* Every 30 minutes, the Giving Forum site's "resource importer" will poll the originating site(s) to see if any new content has been added to the originating site's resource feed.
* If the Giving Forum site's resource importer finds new content, it will be imported and set to "unpublished status."
* The next time the Giving Forum site's resource importer runs, it will see that it's already imported some/all of the content in the originating site's resource feed. That content that's already been imported will not be re-imported, nor will the already-imported nodes be updated.
 
The same process will work for RA site's pulling content from the Giving Forum site.
 
It's important that imported content be imported as "unpublished", so that the Giving Forum and RAs can edit newly imported content before it goes live on their site(s). 
 
If the importing site deletes a node that has been imported, the next time that the importer runs, that content will be re-imported. Drupal only knows if it's imported something in the past if it has a copy of it now. So, if an RA site that's importing content doesn't want one or more imported resources to display in its resource library, it should "unpublished" these nodes.
 
On the full page view of the node, there will be two fields included, one for the “author/source” of the document (i.e. “Dan Brady” or “Forum of Regional Associations of Grantmakers,” and a second for the regional association who shared the document (i.e. “Shared by: Philanthropy Northwest”).

## Knowledgebase URL for Testing

We are using the Forum’s test site, rather than our live site, as the central hub for KB testing. The feed you’ll need to access items contributed to the Knowledgebase during testing is: 

http://test-givingforum.gotpantheon.com/resources.json?token=0zYzKfFKLVBb4QW-e63oYz3a0acWNc25mkjHGtlh-S8

RAs should add this feed to their own test sites by visiting http://test-yourRA.gotpantheon.com/import.

Please note that there is no link in the admin interface to get to the Import page. You have to type in the URL.
 
## KB Items in Search Results  

The search will pick up resources that are both from the shared KB and exclusive to each RA's site. We’ve talked about creating an icon that indicates when a resource is a KB resources through theming, which can then be turned on or off as a RA desires.
