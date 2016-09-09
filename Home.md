# MythTV Space Command remote control for iOS

This is a very simple remote controller for MythTV.  It should work for all recent versions of MythTV because it uses it's network control socket, which hasn't changed in a long time.

I created this app because all the other's out there are nearly impossible to use without having to looking down to see where you're pressing.  I also created this app only for the iPhone 4's screen size.

All contributions to this app are welcome.

## Keypad Screen

[[https://github.com/aoikle/mythtv-space-command/blob/master/Screenshots/screen-shot-keypad.png|alt=Keypad Screen]]

## Channels Screen

[[https://github.com/aoikle/mythtv-space-command/blob/master/Screenshots/screen-shot-channels.png|alt=Channels Screen]]

Pull down the channels screen to update what's currently on.  Tap a channel to change to it.

## Settings Screen

[[https://github.com/aoikle/mythtv-space-command/blob/master/Screenshots/screen-shot-settings.png|alt=Settings Screen]]

The settings screen is in the iOS Settings app.  Enter the IP address of your MythTV front-end and the port number for the remote control socket found under Settings->General.  Also make sure you have enabled the network remote control checkbox as well also found under Settings->General.  After enabling the remote control interface in MythTV, you might need to restart the front-end for it to actually get enabled. 

Note: Mute level is not yet implemented.

## Troubleshooting

Before you can use MythTV Space Command, verify that you have done the following.

1. On your iPhone, under Settings->MythTV Space Command, set up the IP address and port number of the MythTV Frontend's Network Remote Control Interface found in Settings->General.
2. You have enabled the Network Remote Control Interface enabled in MythTV Frontend Settings->General. If it was unchecked, select the checkbox and restart the front-end now.
3. It it's still not working, close the app and re-open to reconnect to the frontend.



