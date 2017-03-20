# Onboarding Manual

## From an end-user perspective

For the end-user, the process will look like this:

1. Computer will arrive sealed
2. When powering it on, it will display the standard Setup Assistant, but ask for a LDAP Login/Password
3. After the usual Setup Assistant panes, user will arrive on the desktop
4. After a few seconds, CasperSplash will appear. It will show progress on the installation of software and give user additional information
5. When all the critical software is installed, user can click on "Continue" and start working!


## From a MacAdmin perspective

SplashBuddy relies on:

1. Configuring and packaging SplashBuddy
2. Configuring the JSS

## Overview

### Jamf Policies

After successful enrollment, the `enrollmentComplete` trigger will fire. Every policy with this trigger and scoped to the current machine will execute alphanumerically.

Tip: Prefix policies with a two digit number. This will be used someday to show a progress bar.

![][1]

[1]: images/installing-splashbuddy/jamf-policies.png

### SplashBuddy Policy

The SplashBuddy policy will download and install SplashBuddy. It will then load the LaunchAgent.

![][2]

[2]: images/installing-splashbuddy/splashbuddy-policy.png

### SplashBuddy LaunchAgent

The LaunchAgent is responsible for launching SplashBuddy at the right time. It will fire at login and every 10 second. When the use click on "Continue" (or use CMD+ALT+Q), an empty file will be set at `~/Library/Containers/io.fti.SplashBuddy/Data/Library/.SplashBuddyDone` and SplashBuddy will not relaunch.

Tip: this allows you to reboot the computer in the middle of the process.

Note: LaunchAgent will still run the script. Make sure you uninstall it.

![][3]

[3]: images/installing-splashbuddy/splashbuddy-launchagent.png

### SplashBuddy Internals

At launch, SplashBuddy will read the preferences and setup the view. It will then parse `/var/log/jamf.log` and modify the Software data accordingly. 

When all critical software is installed, the "Continue" button will activate.

Clicking on the "Continue" button will create an empty file at `~/Library/Containers/io.fti.SplashBuddy/Data/Library/.SplashBuddyDone` and quit the application.

![][4]

[4]: images/installing-splashbuddy/splashbuddy-internals.png

## Prepare for deployment

I created a simple-ish way to deploy SplashBuddy. It will:

1. Install the preferences file in `/Library/Preferences/io.fti.SplashBuddy.plist`
1. Install all the assets in `/Library/Application Support/SplashBuddy/`
1. Install a LaunchAgent
1. Launch SplashBuddy 
1. Relaunch SplashBuddy every 10 seconds as soon as user is logged in, until user clicked on Continue button (note: you can also touch `~/Library/Containers/io.fti.SplashBuddy/Data/Library/.SplashBuddyDone` or `sudo launchctl remove io.fti.SplashBuddy`)

Note: it's your responsibility to uninstall SplashBuddy!

### Getting the Example Assets

1. Go to [https://github.com/ftiff/SplashBuddy/releases](https://github.com/ftiff/SplashBuddy/releases) 
1. Download the latest SplashBuddy-Installer.zip
1. Unzip it

![][5]

[5]: images/installing-splashbuddy/getting-the-example-assets.png

### SplashBuddy Assets

Navigate to `payload/Library/Application Support/SplashBuddy` 

Here reside:

1. The icons (32x32 in PNG format)
1. The latest application (SplashBuddy.app)
1. The script that will launch SplashBuddy.app (called by the LaunchAgent)
1. The HTML page that will be displayed to the user (with some localizations)

![][6]

[6]: images/installing-splashbuddy/splashbuddy-assets.png

### Edit Preferences (1)

In `payload/Library/Preferences` you will find `io.fti.SplashBuddy.plist`

This is a Property List (plist) in XML format which contains:

* Which software to monitor
* The name of the HTML file

A good editor is PlistEdit Pro, available at [https://www.fatcatsoftware.com/plisteditpro/](https://www.fatcatsoftware.com/plisteditpro/)

![][7]

[7]: images/installing-splashbuddy/edit-preferences--1-.png

### Edit Preferences (2)

Each software reside in the "applicationsArray" and have the following keys:

* **canContine**: can the process continue before this software is installed?
* **description**: the second display line (see next screenshot)
* **displayName**: the name of the software
* **iconRelativePath**: a 32x32px PNG icon residing in `/Library/Application Support/SplashBuddy/`
* **packageName**: the name of the package (currently it is [packageName]-version.pkg -- eg. "Google Chrome-57.0.2987.98.pkg" needs "Google Chrome")
1. Select "0"
1. Copy and Paste to use this as a template. Do not modify the Class.
1. Order them the same as the JSS (note: the index number won't change -- double check with the XML at the bottom of the window)

![][8]

[8]: images/installing-splashbuddy/edit-preferences--2-.png

### Main Window keys

![][9]

[9]: images/installing-splashbuddy/main-window-keys.png

### Modifying HTML

In `payload/Library/Application Support/SplashBuddy/` reside presentation.html and the localizations (presentation_XX.html).

The localizations are optional. If you don't want to use a localization, delete the file. "presentation.html" is mandatory and correspond to english.

Providing or not a localized HTML file won't affect the localization of the rest of the display.

You can embed any reference (images and CSS) into `payload/Library/Application Support/SplashBuddy/`. You can use subfolders, but do not reference outside of this folder (use relative paths).

![][10]

[10]: images/installing-splashbuddy/modifying-html.png

## Configuring Jamf Pro

### Packages

All the packages need to be in the form NAME-VERSION.pkg. Only one dash ('-') is allowed per package.

For example:

* **Enterprise Connect**: Enterprise Connect-1.6.4.pkg
* **TextMate**: TextMate-2.0rc4.pkg

![][11]

[11]: images/installing-splashbuddy/packages.png

### Policies

You then need to create the policies. I suggest the following:

* Assign the category "@_Enrollment" to distinguish them from the rest
* Use Ongoing Frequency with Enrollment Trigger
* Prefix them with a two-digit number to put them in a specified order (will be used someday for percentage)
* Add a dummy policy with User Interaction > Start Message "Please wait…" to show progress while SplashBuddy is being downloaded, installed and launched
* Put the SplashBuddy Policy as early as possible

Other ways:

* Create a postinstall script in SplashBuddy installation package that will launch every other policy with `jamf policy -trigger XXXXX`
* Use only SplashBuddy in the Enrollment Trigger, then the rest in "Recurring Check-In/Ongoing" with the right Smart Group Scope (great to recover from a failed enrollment).

![][12]

[12]: images/installing-splashbuddy/policies.png