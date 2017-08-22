# Onboarding Manual

## Why SplashBuddy? 
After enrolling a Mac client with Jamf Pro, the user usually gets no feedback on the policies and installations running in the background. This can be a frustrating experience for the user, applications and settings are ‘missing’. SplashBuddy solves this problem by showing the user a customizable screen with progress markers right after enrollment.

## From an end-user perspective

For the end-user, the process will look like this:

1. Computer will arrive sealed
2. When powering it on, it will display the standard Setup Assistant, but ask for a LDAP Login/Password
3. After the usual Setup Assistant panes, user will arrive on the desktop
4. After a few seconds, SplashBuddy will appear. It will show progress on the installation of software and give user additional information
5. When all the critical software is installed, user can click on "Continue" and start working!


## From a MacAdmin perspective

SplashBuddy relies on:

1. Configuring and packaging SplashBuddy
2. Configuring the JSS

## Overview

### Jamf Policies

After successful enrollment, Jamf Pro's `enrollmentComplete` trigger will fire. Every policy with this trigger and scoped to the current machine will execute alphanumerically.

Tip: Prefix policies with a two digit number. This will be used someday to show a progress bar.

![][1]

[1]: images/installing-splashbuddy/jamf-policies.png

### SplashBuddy Policy

The SplashBuddy policy will download and install the SplashBuddy installation package. The installation package contains the application, its settings, customized assets and the LaunchAgent property list. The installation package will load the SplashBuddy LaunchAgent as a postinstall script.

![][2]

[2]: images/installing-splashbuddy/splashbuddy-policy.png

### SplashBuddy LaunchAgent

The LaunchAgent is responsible for launching SplashBuddy at the right time. It will fire at login and every 10 seconds. When the user clicks on "Continue" (or use CMD+ALT+Q), an empty file will be created at `~/Library/Containers/io.fti.SplashBuddy/Data/Library/.SplashBuddyDone`. If this file exists SplashBuddy will abort launch.

**Tip**: this configuration will relaunch SplashBuddy, even if the installation policies or the user reboots the Mac while installing.

**Note**: The LaunchAgent plist will still launch SplashBuddy. Make sure you uninstall it when the installation is complete.


![][3]

[3]: images/installing-splashbuddy/splashbuddy-launchagent.png

### SplashBuddy Internals

At launch, SplashBuddy will read the preferences and setup the view. It will then parse `/var/log/jamf.log` and interpret the Software data accordingly. 
When all required software is installed, the "Continue" button will activate.
Clicking on the "Continue" button will create the empty file at `~/Library/Containers/io.fti.SplashBuddy/Data/Library/.SplashBuddyDone` and quit the application.

![][4]

[4]: images/installing-splashbuddy/splashbuddy-internals.png

## Configuring Jamf Pro

### Packages

All the packages need to be named in the form NAME-VERSION.pkg. Only one dash (`-`) is allowed per package.

For example:

* **Enterprise Connect**: Enterprise Connect-1.6.4.pkg
* **TextMate**: TextMate-2.0rc4.pkg

![][11]

[11]: images/installing-splashbuddy/packages.png

### Policies

You then need to create the policies. I suggest the following:

* Assign the category "@_Enrollment" to distinguish them from the rest (optional)
* Set the frequency to 'Ongoing'
* Set the trigger to 'Enrollment'
* Prefix the policy names with a two-digit number to put them in a specified order (will be used in future versions for progress display)
* Add an empty policy with the User Interaction > Start Message "Please wait…" to show progress while SplashBuddy is being downloaded, installed and launched. This will be your first policy, labelled ’00 Please Wait’
* Put the SplashBuddy Policy as early as possible (label it ’05 SplashBuddy’)


![][12]

[12]: images/installing-splashbuddy/policies.png

## Prepare for deployment

To deploy SplashBuddy, you need to:

1. Install the preferences file in `/Library/Preferences/io.fti.SplashBuddy.plist`
1. Install all the assets in `/Library/Application Support/SplashBuddy/`
1. Install the LaunchAgent
1. Load the LaunchAgent which will, in turn, launch SplashBuddy 
1. Relaunch SplashBuddy every 10 seconds as soon as user is logged in, until user clicked on Continue button (note: you can also touch `~/Library/Containers/io.fti.SplashBuddy/Data/Library/.SplashBuddyDone` or `sudo launchctl remove io.fti.SplashBuddy`)

You will find in the root of the Assets folder the build_pkg.sh script which you can use to build the SplashBuddy package for you once you have modified the html files and the plist for your environment. See below for explanations of the customisation. 

**Note**: it's your responsibility to uninstall SplashBuddy when the initial installation process is complete.

### Getting the Example Assets

1. Go to [https://github.com/ftiff/SplashBuddy/releases](https://github.com/ftiff/SplashBuddy/releases) 
1. Download the latest SplashBuddy-Installer.zip and the SplashBuddy.app
1. Unzip it

![][5]

[5]: images/installing-splashbuddy/getting-the-example-assets.png

### SplashBuddy Assets

Navigate to `payload/Library/Application Support/SplashBuddy` 

Here reside:

1. The SplashBuddy application: (`SplashBuddy.app`)
1. The script that will launch SplashBuddy:  `SplashBuddy.launch.sh` (called by the LaunchAgent)
1. The HTML page that will be displayed to the user: `presentation.html` (and optional localizations: `presentation_XX.html`, where XX is the two letter language code)
1. Application icons (128x128px in PNG format)
1. The payload also contains a LaunchAgents folder with the launchd plist and a Preferences folder with the preference file: `io.fti.SplashBuddy.plist`

![][6]

[6]: images/installing-splashbuddy/splashbuddy-assets.png

### Edit Preferences (1)

In `payload/Library/Preferences` you will find `io.fti.SplashBuddy.plist`

This is a Property List (plist) in XML format which contains:

* Which software to monitor
* The name of the HTML file

A good editor is either Xcode (free on the Mac App Store) or PlistEdit Pro, available at [https://www.fatcatsoftware.com/plisteditpro/](https://www.fatcatsoftware.com/plisteditpro/)

![][7]

[7]: images/installing-splashbuddy/edit-preferences--1-.png

### Edit Preferences (2)

The `applicationsArray` key contains an array (list) of the policies (installation steps) SplashBuddy will display.

Each item in the list is a dictionary (dict) and has the following keys:

* **canContinue**: is this a required step, i.e. can the process continue before this software is installed?
* **description**: the second display line (see next screenshot). Can be used for more detail
* **displayName**: the name of the software
* **iconRelativePath**: a 128x128px PNG icon residing in `/Library/Application Support/SplashBuddy/`
* **packageName**: the name of the package (currently it is [packageName]-version.pkg -- eg. "Google Chrome-57.0.2987.98.pkg" needs "Google Chrome”)

1. Select the first item in the list, labeled "0"
2. Copy and Paste to use this as a template. Do not modify the Class (it should be Dictionary).
3. Change the values of the keys in the new items to match the installation policies in Jamf Pro
4. Keep the items in the same order as the installation policies in the JSS (note: the index number won't change -- double check with the XML at the bottom of the window)

There is another key, `htmlPath`. It points to the name of the HTML file you want to use. By default it is `presentation.html`. This HTML file and all its assets must be located in `/Library/Application Support/SplashBuddy/`.

![][8]

[8]: images/installing-splashbuddy/edit-preferences--2-.png
TODO: show all three items

### Main Window keys

![][9]

[9]: images/installing-splashbuddy/main-window-keys.png

### Modifying HTML

The `presentation.html` in `payload/Library/Application Support/SplashBuddy/` is displayed in the large pane on the left of the SplashBuddy window.
The localizations (`presentation_XX.html`) are optional. If you don't want to use a localization, delete the file. However, if the system is set to a different language before SplashBuddy launches then the interface of SplashBuddy will be localized, even if a localized `presentation_XX.html` is missing. This might look odd, so you want to anticipate this and provide the localization.

`presentation.html` is mandatory and used for the default macOS language (English).

You can embed any reference (images, CSS, other media) into `payload/Library/Application Support/SplashBuddy/`. You can create and organize the assets in subfolders, but do not reference outside of this folder — always use relative paths.

![][10]

[10]: images/installing-splashbuddy/modifying-html.png
