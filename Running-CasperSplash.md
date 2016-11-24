#Preparing for CasperSplash

##CasperSplash components

These components are required for CasperSplash to Execute properly:

- CasperSplash app
- .plist file for preferences
- html file for webview
- icons for each software
- postinstall script

##Launching at the right time

This is were things are a bit tricky. CasperSplash should be launched:

- As a local user (501)
- Preferrably after Setup Assistant

We don't control when CasperSplash will be installed and launch. I've seen it start during setup assistant as _mbsetupuser. 

My current setup is:

1. Install CasperSplash, Assets and Plist
2. Setup a LaunchAgent that will start if `currentuser = 501` and `Finder is running`


![CasperSplash Launch Diagram](CasperSplash-launch.png)

## Package structure

Folder         | Use     |
---------------|---------|
/Library/CasperSplash/CasperSplash.app | The Application   |
/Library/CasperSplash/Assets/*.png | Icons used for the software table
/Library/CasperSplash/Assets/postinstall.sh | script run when user click on "Continue" button
/Library/CasperSplash/Assets/webview.html | html file that will be presented to the user (other files needed by this view such as CSS and JS should be in the same folder)
/Library/Preferences/io.fti.CasperSplash.plist | Plist with the settings 
/Library/LaunchAgents/io.fti.CasperSplash.plist | CasperSplash LaunchAgent
postinstall | to load the LaunchAgent

## Plist structure

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>applicationsArray</key>
	<array>
	<!-- Insert Applications here -->
	</array>
	<key>assetPath</key>
	<string>/Library/CasperSplash/Assets/</string>
	<key>htmlPath</key>
	<string>webview.html</string>
	<key>postInstallAssetPath</key>
	<string>postinstall.sh</string>
</dict>
</plist>
```

Key         | Type | Use     |
------------|------|---------|
applicationsArray | Array | See Below |
assetPath | String | Absolute path to Assets |
htmlPath | String | Relative path to html file |
postInstallAssetPath | String | Relative path to script |

### applicationsArray
```xml
<dict>
	<key>canContinue</key>
	<false/>
	<key>description</key>
	<string>SSO</string>
	<key>displayName</key>
	<string>Enterprise Connect</string>
	<key>iconRelativePath</key>
	<string>enterpriseconnect.png</string>
	<key>packageName</key>
	<string>EnterpriseConnect</string>
</dict>
```

Key         | Type | Use     | Example |
------------|------|---------|---------|
canContinue | Bool | Continue button will activate when *all* applications with `canContinue = false` are installed (_Can_ the user _continue_ if this software is not yet installed? YES/NO) | true |
displayName | String | Name of the application, displayed to the user | Google Chrome |
description | String | Second line displayed to the user | Browser |
iconRelativePath | String | filename for icon | googlechrome.png |
packageName | String | Name of package ( from the convention `NAME-VERSION.pkg` -- use only NAME) | GoogleChrome |

## Assets

### HTML file

Standard HTML file. You can use CSS and Javascript. Refrain from using remote content.

### Icon files

Use 128x128 png files. 

### Postinstall Script

Any script will do. Make sure you add the shebang at the beginning of the file.

```
#!/bin/bash

echo "Hello world."
```