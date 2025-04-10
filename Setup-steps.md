1. Install the plugin using Unity Package Manager
2. Create a new developer account and setup a new app
   - Open `AppSettings` (Scriptable Object) from the asset root folder
   - If you have `Invoice Number`, paste it to `Invoice Number` field. Otherwiser, leave it empty. Visit [Plans](https://github.com/hippogamesunity/PlayID/wiki/Plans) for more information.
   - Press `Developer configuration` button and sign in, a new developer account will be created
   - Get `Secret Key` and `Client Id` from the output
   - If you're already a Play ID developer, your configuration will be displayed
   - If you need to register one more app, please email your request to `hippogamesunity@gmail.com`
3. Come up with an unique `Redirect URI Scheme` that will be used to activate your app with **Deep Linking** (for example: `myapp`). **AVOID** uppercase and special letters!
4. Return to Unity and open `PlayId/AppSettings` (Scriptable Object)
   - Set `Secret Key` and `Client Id`
   - Clear `RedirectUriWhitelist` and add `[YOUR_REDIRECT_URI_SCHEME]://oauth2/playid` to `RedirectUriWhitelist` (for example: `myapp://oauth2/playid`)
   - Set `Name` and `Icon`
   - Optionally, set `Remote Config` and `Leaderboards`
   - Press `Save`
5. Open `PlayId/Resources/AuthSettings` (Scriptable Object), set `Client Id` and `Redirect URI Scheme`
6. Setup **Deep Linking**
   - For **Android**: our package already contains a default `Plugins/Android/AndroidManifest.xml`. If you already have your own manifest, add `<data android:scheme="[YOUR_REDIRECT_URI_SCHEME]" />` at the end of `<intent-filter>` (for example: `<data android:scheme="myapp" />`).
   - For **iOS and macOS**: navigate to `Player Settings > Other > Configuration` and add your `Redirect URI Scheme` to `Supported URL schemes`. In Xcode, make sure that the URL scheme is added ([Register your URL scheme](https://developer.apple.com/documentation/xcode/defining-a-custom-url-scheme-for-your-app#Register-your-URL-scheme)).
   - For **Universal Windows Platform**: navigate to `Player Settings > Publishing Settings` and set `Protocol` as your `Redirect URI Scheme`, then enable `InternetClient` in `Capabilities`.
   - For **Windows**: refer to [Settings for Windows](https://github.com/hippogamesunity/PlayID/wiki/Settings-for-Windows) section.
8. Run `Examples` scene and test sign-in