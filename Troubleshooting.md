### The app is not resumed/launched after users perform sign-in on Android
Refer to the manual and check AndroidManifest.xml.

### The name 'Registry' does not exist in the current context
Set `Other Settings > Api Compatibility Level = .NET Framework` as described in [Settings for Windows](https://github.com/hippogamesunity/PlayID/wiki/Settings-for-Windows).

### DeploymentOperationFailedException: No activity in the manifest with action MAIN and category LAUNCHER.
Unity 6 introduces changes like [UnityPlayerGameActivity](https://docs.unity3d.com/Manual/android-application-entries-set.html) as the default activity entry point. You can switch back to Activity or update AnroidManifest.xml (replace `com.unity3d.player.UnityPlayerActivity` with `com.unity3d.player.UnityPlayerGameActivity`).

### Sign-in doesn't work from emulators
For security reasons Google and other platforms allow OAuth in trusted browsers only. Requests from embedded browsers (web views) and emulators may be blocked.