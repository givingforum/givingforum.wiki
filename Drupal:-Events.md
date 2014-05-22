# Add to Calendar Display Problem for All-day Events

See: http://drupal.org/node/1561744.

Val, I'm placing this in the backlog. It's really an issue with various calendar formats having different specifications and technical implementations for adding full-day events to 3rd-party calendars.

The easiest solution is to encourage folks to set a start/end date/time for full-day events.

# Working with Time Zones

Users can configure their own time zone settings. The site can have a default time zone. Events are entered in the site-wide time zone. Time zones are not currently configurable on a per-event basis.

http://test.givingforum.gotpantheon.com/node/add/event - add helpful text above the time zone, so users know what it is.

Unfortunately, we don't have control over the layout of this field. Your suggestion makes a lot of sense, but the field formatter is provided by the contributed module. I think that you'll need to train around this?

# Add to Calendar and Google

You get error 414 - The requested URL /calendar/event... is too large to process. That’s all we know.

This isn't actually a bug in the module, but the test data. In short, the location field technically can contain more characters than allowed by Google. These test event nodes include the maximum character count - causing the error that you see.

For better or worse, this is simply a limitation in using Drupal fields with this particular Google tool. Even if we could provide a more stringent character limit on the input value, that would present the opposite problem - where you wouldn't be able to do what you want on the Drupal site b/c of the Google limitation.

I'm marking this as wontfix. I think that we're making the most reasonable compromise. As always, please feel free to reopen.

# Event Callout Image dimensions

Set the max resolution to 200x150

# Calendar picker - can only select dates, not month or year

Marking this as wontfix. For better or worse, this is the date picker that we have available to us in Drupal.

I know that it's not necessarily the most intuitive, but this is a user error issue. If you change the month/year at the top of the picker, you still have to select a date to make a change. This is actually by design. It wouldn't make sense to cycle though months changing the value in the date field automatically.

# If Event Listing Disappears

If your event listing is not showing, try clearing the cache on your site by hovering over the Home icon in the admin menu, then selecting "Flush all caches." That should bring them back. This is a hiccup with the Search API Index. Events should return instantly.