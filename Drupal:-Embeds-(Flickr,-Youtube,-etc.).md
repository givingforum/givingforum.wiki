Creating embeds in Drupal can be a little tricky and if you are running a site that forces users to use SSL (i.e. - your site redirects to "https" this process has an important detail that is required or your browser will not display the content.

#Embedding YouTube Videos# 

1. Find the desired video on Youtube
2. Click on the share button and choose the embed tab
3. Select the desired embed size for your video.  Remember that if you are using a mobile design that you may want a smaller video size so it displays correctly as the site scales down on mobile devices
4. Copy the Embed Code form the YouTube Window.
It should look like:  `<iframe width="420" height="315" src="//www.youtube.com/embed/uLjBpzvUhXM" frameborder="0" allowfullscreen></iframe>`
5. Edit the Page you want to embed the Video, switch the editor to Plain Text mode. 
6. Find the place in the page that you want to embed the video and paste the embed code from Step 4 in the code.
7. Switch to the text editor back to Full HTML.
8. Your video will now be placed on the page but text does not wrap around it by default.  If you like this layout then you can save, if you want the video to float left or right, proceed to the next step.
9. Right click on the Flash/iFrame Window and choose properties for the window.
10. Set the float left or right, if you want padding you must go to the advanced tab in this window and add it using the Style section.
For a video floated left, you want padding on the right so you would enter `padding-right:20px` to create 20 pixels of padding on the right side of the video.  For a video that has been floated right, you want padding on the left of the video and would enter `padding-left:20px`
11. Click OK when you are done floating or styling the embedded content.
12. Save your Node.

#Embedding YouTube into Responsive Sites

For responsive sites, substitute 100% for the width instead of using an exact pixel number. The video should resize with your browser and look good on all devices.

#Embedding Flickr#
_**Note: If you plan to redirect all traffic to https:// and use SSL you must modify the embed code for Flickr embeds or they will not display.  **_
Flick Embeds work almost exactly the same with the exception above that requires you to alter the embed code.  So follow the same instructions as above and when you get to step 6, make this one modification if you are forcing SSL.

If you copy the Embed code from Flickr you will get something similar to the following code:
`<iframe src="http://www.flickr.com/photos/michiganfoundations/11176088573/in/set-72157638289078205/player/" width="320" height="213" frameborder="0" allowfullscreen webkitallowfullscreen mozallowfullscreen oallowfullscreen msallowfullscreen></iframe>`

Paste the Code in the page using the instructions above and at step 6 you will past the code then you must look for the following string `src="http://www.flickr.com/photos/michi..."`

Then replace the http with **https** in the code and then continue on with the directions.  Just remember that if you forget to do this you will most likely have a blank white space where the Flickr embed is supposed to be when users are viewing the site.

# Embedding other Content #
The process for any video or iframe embeds should work using the first set of instrcutions.  The tip for Flickr embeds is very important as you work with other content providers and they may require the same modifications to the source of the emebed as noted in the Flickr example.