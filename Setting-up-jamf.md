# Setting up Jamf | Pro

On Jamf, policies are run in [alphabetical order](https://www.jamf.com/jamf-nation/discussions/14638/does-the-package-index-determine-order-of-policies-as-well).

An idea for the setup is:

- Create an _Enrollment category (to group policies at top and better see how they flow)
- Prefix enrollment policies with two digits incremented by 10 (eg. "00 SplashBuddy", "10 Microsoft Office")
- Assign packages with name `[NAME]-[VERSION].pkg` (eg. `Microsoft Office-15.28.pkg`)
