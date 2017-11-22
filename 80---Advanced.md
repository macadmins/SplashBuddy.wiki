# Advanced

## SoftwareArray

When SplashBuddy launches, `/Library/Preferences/io.fti.SplasbBuddy.plist` is read and the Software items are built in SoftwareArray and tagged as `displayToUser`.

Then SplashBuddy starts parsing `/var/log/jamf.log` and either updates or creates the Software items in SoftwareArray.

SoftwareArray is continuously evaluated and the following notifications are set:

- CanContinue
- DoneInstalling
- AllSuccess
- ErrorWhileInstalling
- Processing

![](/Users/fti/Git/SplashBuddy.wiki/images/SB_SoftwareArray.png)

These notifications are caught by the GUI and actions are performed:

![](/Users/fti/Git/SplashBuddy.wiki/images/SB_SoftwareArray_Actions.png)