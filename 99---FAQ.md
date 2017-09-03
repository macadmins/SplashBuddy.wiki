## How does the ordering of software works?

SplashBuddy displays the Software in the order you specified in the `.plist`. 

Jamf Pro *usually* runs policies in [alphanumerical order](https://www.jamf.com/jamf-nation/discussions/14638/does-the-package-index-determine-order-of-policies-as-well).

An idea for the setup is:

- Create an _Enrollment category (to group policies at top and better see how they flow)
- Prefix enrollment policies with two digits incremented by 10 (eg. "00 SplashBuddy", "10 Microsoft Office")

## I don't see the changes I just made in the `.plist`

In theory, `.plist` files shouldn't be edited by hand and are cached by the system (using `cfprefsd`). 

To refresh the cache:

- Make changes in `io.fti.SplashBuddy.plist` and save
- Quit SplashBuddy
- Run `sudo killall -HUP cfprefsd` in the terminal
- Launch SplashBuddy again

## I don't see the background (or I want to debug the app)

The version from the "Releases" page is compiled as "Release", but Xcode project is by default in "Debug".

**Debug Mode:**

- No background window
- SplashBuddy won't stay on top

**Release Mode:**

- Background window
- Force Quit, app switcher are disabled
- Use CMD+ALT+Q to quit SplashBuddy

To change this behavior: 

1. go to Product > Scheme > Edit Scheme… 
2. Select "Run" in the left pane
3. Change Build Configuration to "Release"

![](images/Debug-vs-Release.png)

## Where are the logs?

You can see the logs using either one of these commands: 

`log show --predicate "subsystem = 'io.fti.SplashBuddy'"  --last 10mn`

or (equivalent to `tail -f`):

`log stream --predicate "subsystem = 'io.fti.SplashBuddy'"`

Add `--info` or `--debug` to see more logs.