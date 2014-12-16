2.6.7 Release Notes

1. Change registration type mappings: instead of mapping salesforce ID to the opportunity, change this on the drupal side to “related entities” – “line item”. Do so in all registration type mappings (custom, default, etc)
2. Resave all enabled products (connected to open registrations) – if you skip this, confirmation emails won’t send. Note: You have to fill in the email subject line within the product now (new field)
3. Check permissions on all event registration types (seeing lots of permissions changed so anonymous can register, other weird settings, etc)
4. Check rules: registration specific confirmation email (revise language so it makes sense)

Suggestions When Testing Releases 

1. Check mappings (remap). Register for an event and observe results. If opportunity created and campaign member created but NOT connected, check that line item is mapped to opportunity.
2. Registration-Related Issues: Registration email didn’t send: re-save the products.
3. Rules: Check rules for changes/updates: for new rules, check language and edit as needed.