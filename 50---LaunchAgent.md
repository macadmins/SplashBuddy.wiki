# LaunchAgent
**Note**: The LaunchAgent is provided in the example Installer

SplashBuddy policy can be executed at any time after the Setup Assistant - User Creation step. It can also execute above the Setup Assistant, which is usually not wanted. 

![](images/SplashBuddy-launch.png)

To make sure SplashBuddy executes while the user is logged in, we need to install a LaunchAgent.

It consists as a loop, running every 10 seconds that will:

1. Check if SplashBuddy exists
2. Check if User is not `_mbsetupuser`
3. Check if User is on desktop (Finder process exists)
4. Check if `~/Library/Containers/io.fti.SplashBuddy/Data/Library/.SplashBuddyDone` doesn't exist

If not, the script will exit (and be re-executed 10 seconds later). 

If yes, it will launch SplashBuddy. When SplashBuddy terminates, it will create the file  `~/Library/Containers/io.fti.SplashBuddy/Data/Library/.SplashBuddyDone`. This will stop the app from reopening every 10 seconds.

**Note**: You are responsible for removing the LaunchAgent and all assets from the system (see below).

### /Library/LaunchAgents/io.fti.SplashBuddy.launch.plist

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

# This file should be called by a LaunchAgent
# Its goal is to ensure SplashBuddy only executes when user is on the desktop.

# I suggest you create a Policy to Remove and uninstall the LaunchAgent
# We cannot do it here as LaunchAgent are executed by the user.


loggedInUser=$(python -c 'from SystemConfiguration import SCDynamicStoreCopyConsoleUser; import sys; username = (SCDynamicStoreCopyConsoleUser(None, None, None) or [None])[0]; username = [username,""][username in [u"loginwindow", None, u""]]; sys.stdout.write(username + "\n");')


app="/Library/Application Support/SplashBuddy/SplashBuddy.app"
doneFile="/Users/${loggedInUser}/Library/Containers/io.fti.SplashBuddy/Data/Library/.SplashBuddyDone"

# Check if:
# - SplashBuddy is not already running
# - SplashBuddy is signed (is fully installed)
# - User is in control (not _mbsetupuser)
# - User is on desktop (Finder process exists)
# - Done file doesn't exist

function appInstalled {
    codesign --verify "${app}" && return 0 || return 1
}

function appNotRunning {
    pgrep SplashBuddy && return 1 || return 0
}

function finderRunning {
    pgrep Finder && return 0 || return 1
}

if appNotRunning \
	&& appInstalled \
	&& [ "$loggedInUser" != "_mbsetupuser" ] \
	&& finderRunning \
	&& [ ! -f "${doneFile}" ]; then

    open -a "$app"
	
fi

exit 0

```


### Jamf Policy to Remove SplashBuddy

As an example, you might want to run a policy which will remove all SplashBuddy components from the system:

- Trigger when file `~/Library/Containers/io.fti.SplashBuddy/Data/Library/.SplashBuddyDone` exists
- Delete `/Library/LaunchAgent/io.fti.SplashBuddy.launch.plist`
- Delete `/Library/Application Support/SplashBuddy` 
- Run Unix command `launchctl remove io.fti.SplashBuddy.launch`
