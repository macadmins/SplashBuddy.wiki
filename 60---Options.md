# Options

## Continue Action (1.1+)

- `Restart`
- `Shutdown`
- `Logout`
- Launch Application by setting a path, for example `/Applications/Enterprise Connect.app`
- `Hidden`
- `Quit`

## Hide Sidebar (1.1+)

You can hide the sidebar by setting `hideSidebar` to `true`

![](images/hideSidebar_1.1.png)

## Hide Background (1.1+)

For debug purposes, you can hide the background by setting `hideBackground` to true.

You set it in the `plist` or use use it as a flag while launching the app: 
`SplashBuddy.app/Contents/MacOS/SplashBuddy -hideBackground true`

## Other Options

- Quit SplashBuddy and set `.SplashBuddyDone` by using CMD+ALT+CTRL+Q