## Plugin Installation
* In the Bubble dashboard, go to "Plugins".
* Click on "+ Add Plugins".
* Search for "Sociocs - Click to Chat by WhatsApp".
* Click on "Install".

## Plugin Configuration

### Sociocs
* Sign up or login on https://app.sociocs.com.
* Select "WhatsApp (with Twilio)" or "WhatsApp (with Gupshup)" in the "Connect a new channel" page. If you are an existing user, after logging in, click on "Channels" menu on the top, click on "+" button to go to the "Connect a new channel" page.
* Finish the channel setup by following the instructions on the selected channel setup page.
* Go to "Connect a new channel" page again (click on "Channels" on the top menu, and click on "+" button), and select "Click to Chat by WhatsApp". Enter information and click "Next".
* You should see a code sample, find these values in the code sample: "data-channel", and "data-prompt-text". These fields are referred without "data-" prefix in the below steps (e.g. "data-channel" is referred as "channel" etc.)

### Bubble Editor
* Go to the "Sociocs - Click to Chat by WhatsApp" plugin in the Bubble Editor.
* Add "channel", and "prompt-text" configuration parameters.
* Bubble also shows fields for adding dev keys (i.e. "channel - dev.", and "prompt-text - dev."). You can leave them blank.

That's it! Refresh your Bubble web app page, and you should see a chat bubble on bottom right.

User inquires can be seen and replied-to from https://app.sociocs.com or [mobile app](https://mobileapps.page.link/sociocs). **Don't forget to enable browser and mobile app notifications, so that you can reply to your users/customers right away.**