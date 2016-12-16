CasperSplash policy can be executed at any time after the Setup Assistant User Creation step. It can also execute above the Setup Assistant. 

![](CasperSplash-launch.png)

To make sure CasperSplash executes while the user is logged in, we need to install a LaunchDaemon.

It consists as a loop, running every 10 seconds that will:

1. Check if CasperSplash exists
2. Check if User is not _mbusersetup
3. Check if User is on desktop (Finder process exists)
4. Check if `~/Library/.CasperSplashDone` doesn't exist

If not, it will exit (and be re-executed 10 seconds later). 

If yes, it will execute CasperSplash. Make sure you touch `~/Library/.CasperSplashDone` when user click on "Continue". Otherwise it will reopen every 10 seconds.

### /Library/LaunchDaemons/io.fti.CasperSplash.launch.plist

```xml 
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>StartInterval</key>
    <integer>10</integer>
    <key>RunAtLoad</key>
    <true/>
    <key>Label</key>
    <string>io.fti.CasperSplash.launch</string>
    <key>ProgramArguments</key>
    <array>
        <string>/Library/CasperSplash/CasperSplash.launch.sh</string>
    </array>
    <key>StandardErrorPath</key>
    <string>/Library/CasperSplash/CasperSplash.launch.err</string>
    <key>StandardOutPath</key>
    <string>/Library/CasperSplash/CasperSplash.launch.out</string>
</dict>
</plist>
```

### /Library/CasperSplash/CasperSplash.launch.sh

```bash
#!/bin/bash
plist="/Library/LaunchDaemons/io.fti.CasperSplash.launch.plist"

loggedInUser=$(/bin/ls -l /dev/console | /usr/bin/awk '{ print $3 }')
app="/Library/CasperSplash/CasperSplash.app"
doneFile="/Users/${loggedInUser}/Library/.CasperSplashDone"

# Check if:
# - CasperSplash binary exists (is fully installed)
# - User is in control (not _mbusersetup)
# - User is on desktop (Finder process exists)

if [ -f "$app"/Contents/MacOS/CasperSplash ] \
	&& [ "$loggedInUser" != "_mbusersetup" ] \
	&& [ $(pgrep Finder | wc -l) -gt 0 ] \
	&& [ ! -f "${doneFile}" ]; then

    open -a "$app"
	
	# Remove and uninstall the LaunchDaemon
	# 
	# I suggest you create a Policy that will do the following
	# it will ensure that CasperSplash restarts if interrupted
	# by a restart.
	#
	# Otherwise, uncomment the following:
	#
    #launchctl remove io.fti.CasperSplash.launch
    #rm "$plist"

fi

exit 0
```

### postinstall (or policy)

```
launchctl load /Library/LaunchDaemons/io.fti.CasperSplash.plist
```

### jamf "99 Remove CasperSplash LaunchDaemon"

- Search for file at `/Library/LaunchDaemons/io.fti.CasperSplash.launch.plist`
- Delete `/Library/LaunchDaemons/io.fti.CasperSplash.launch.plist` if found
- Run Unix command `launchctl remove io.fti.CasperSplash.launch`

![](LaunchDaemon-jamf-99remove.png)