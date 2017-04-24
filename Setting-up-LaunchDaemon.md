SplashBuddy policy can be executed at any time after the Setup Assistant User Creation step. It can also execute above the Setup Assistant. 

![](CasperSplash-launch.png)

To make sure SplashBuddy executes while the user is logged in, we need to install a LaunchDaemon.

It consists as a loop, running every 10 seconds that will:

1. Check if SplashBuddy exists
2. Check if User is not _mbusersetup
3. Check if User is on desktop (Finder process exists)
4. Check if `~/Library/Containers/io.fti.SplashBuddy/Data/Library/.SplashBuddyDone` doesn't exist

If not, it will exit (and be re-executed 10 seconds later). 

If yes, it will execute SplashBuddy. When the user clicks on "Continue" the app will touch  `~/Library/Containers/io.fti.SplashBuddy/Data/Library/.SplashBuddyDone`. This will stop the app from reopening every 10 seconds.

### /Library/LaunchDaemons/io.fti.SplashBuddy.launch.plist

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
    <string>io.fti.SplashBuddy.launch</string>
    <key>ProgramArguments</key>
    <array>
        <string>/Library/Application Support/SplashBuddy/SplashBuddy.launch.sh</string>
    </array>
</dict>
</plist>
```

### /Library/SplashBuddy/SplashBuddy.launch.sh

```bash
#!/bin/bash

loggedInUser=$(/bin/ls -l /dev/console | /usr/bin/awk '{ print $3 }')
app="/Library/Application Support/SplashBuddy/SplashBuddy.app"
doneFile="/Users/${loggedInUser}/Library/Containers/io.fti.SplashBuddy/Data/Library/.SplashBuddyDone"

# Check if:
# - SplashBuddy binary exists (is fully installed)
# - User is in control (not _mbusersetup)
# - User is on desktop (Finder process exists)
# - Application is not already running
function IsRunning()
{
pgrep "SplashBuddy" && return 1 || return 0
}

if IsRunning && [ -f "$app"/Contents/MacOS/SplashBuddy ] \
	&& [ "$loggedInUser" != "_mbusersetup" ] \
	&& [ $(pgrep Finder | wc -l) -gt 0 ] \
	&& [ ! -f "${doneFile}" ]; then

    open -a "$app"
	
	# Remove and uninstall the LaunchDaemon
	# 
	# I suggest you create a Policy that will do the following
	# it will ensure that SplashBuddy restarts if interrupted
	# by a restart.

fi

exit 0
```


### jamf "99 Remove SplashBuddy LaunchDaemon"

- Search for file at `~/Library/Containers/io.fti.SplashBuddy/Data/Library/.SplashBuddyDone`
- Delete `/Library/LaunchDaemons/io.fti.SplashBuddy.launch.plist`
- Delete `/Library/Application Support/SplashBuddy`   (Optional if you don't want it to launch for every new user) 
- Run Unix command `launchctl remove io.fti.SplashBuddy.launch`

![](LaunchDaemon-jamf-99remove.png)