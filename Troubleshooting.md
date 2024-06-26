### The app is not resumed/launched after users perform sign-in on Android
Refer to the manual and check AndroidManifest.xml.

### Sign-in doesn't work from emulators
For security reasons Google and other platforms allow OAuth in trusted browsers only. Requests from embedded browsers (web views) and emulators may be blocked.

### The name 'Registry' does not exist in the current context
Set `Other Settings > Api Compatibility Level = .NET Framework` as described in [Settings for Windows](https://github.com/hippogamesunity/PlayID/wiki/Settings-for-Windows).