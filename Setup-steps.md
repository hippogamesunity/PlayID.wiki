### Setup steps for Unity plugin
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

### Setup steps for websites
1. Visit [https://playid.org/auth/dev?invoice=](https://playid.org/auth/dev?invoice=) (provide your invoice number if you have it, or leave empty)
2. Sign in
3. Save JSON output with your developer information, copy `SecretKey` and `ClientId`
4. Setup your app
   - Run any app for sending POST requests (for example, [reqbin.com](https://reqbin.com/post-online))
   - Prepare a FORM with the following fields: `secret_key` (use your secret key), `client_id` (use your cliend ID), `name` (the name of your app), `redirect` (the list of whitelisted redirect URIs, comma separated), `leaderboards` (leaderbord IDs, comma separated, can be empty), `remote_config` (a string value, can be empty)
   - `redirect` is a redirect URI from your website (for example, `https://website.com/oauth/redirect`), that will receive `state` and `token` with a GET request (it will be called like `https://website.com/oauth/redirect?state=STATE&token=TOKEN`)
   - [optional] to set the app icon, add `icon` field with base64 encoded image (PNG).
   - Submit the FORM to `https://playid.org/app`
5. Authenticate users
   - Redirect the user to `https://playid.org/auth?client_id=CLIENT&state=STATE&device=DEVICE&redirect_uri=URI`, where `client_id` is your client ID, `state` is a random GUID (with the length of 32), `device` is the unique device hash (with the length of 32) and `redirect_uri` is the `redirect` URI from the previous step
   - After the user performs sign-in, it will be redirected to your website with `redirect_uri`
   - Get `state` and `token` from the URI (`?state=STATE&token=TOKEN`)
   - Validate `state` (it should be the same as the one from the initial request)
6. Request user info
   - Send a POST request to `https://playid.org/info` with the `Bearer` header ("Authorization" = "Bearer TOKEN"), use `token` from the previous step
   - Receive JSON with user info
   - If needed, validate the JWT signature (`id_token` property of `TokenResponse`), use [openid-configuration](https://playid.org/.well-known/openid-configuration)