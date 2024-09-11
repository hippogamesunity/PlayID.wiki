# Play ID
**Play ID** is a new social platform that empowers your apps with user Authentication, Remote Config, Cloud Saves, Analytics, Leaderboards and Achievements.

## Authentication
**Play ID Authentication** is OAuth 2.0 web service for Unity. The main goal is to simplify user authentication to `1 call`, with no need to perform complicated setup for each platform. Just redirect users to the main sign-in screen where they can sign in with **Google**, **Apple**, **Facebook**, **X**, **Twitter**, **Telegram** and **Microsoft**. Your app will receive user data using **Deep Linking** (when possible) or with an additional web request.
### User data disclosure
| Data / Platform | Google | Apple | Facebook | X (Twitter) | Telegram | Microsoft | VK |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Name | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ |
| Email | ⬤ | ⬤ | ⬤ | @ | @ | ⬤ | ⬤ |
| Access token | ◍ | ◍ | ◍ | ◍ |  | ◍ | ◍ |
| Refresh token | ◍ | ◍ | ◍ |  |  | ◍ |  |
| ID token (JWT) | ⬤ | ⬤ | ⬤ |  |  | ⬤ |  |

@ - `username` is returned instead of `email`

◍ - we don't expose access tokens at the moment (feel free to request and describe your use cases)

## Remote Config
**Play ID Remote Config** provides your apps with remote configuration that can be requested on app start. Recommended format is JSON.
- adjust game difficulty on fly
- create events and challanges
- adjust service functions (for example, advertisement priority and intervals)

Data size limit is 1024 bytes.

## Cloud Saves
**Play ID Cloud Saves** is cloud storage for saved games and other user data. The main goal is seamless user experience for cross platform apps:
- switch between different devices: mobile phone, tablet and PC
- restore app data when a device was broken / lost / stolen

Data size limit is 4096 bytes (1 record per 1 user per 1 app). Not designed for storing user generated content.

## Leaderboards
**Play ID Leaderboards** provides your apps with online scores.
- challenge your friends
- competition is a good way to increase retention

## Analytics, Achievements
Under development.

## Unity plugin
**Play ID Plugin for Unity** is available on [Unity Asset Store](http://u3d.as/3j37). It provides integration with our web service.

## Setup steps
1. Install the plugin using Unity Package Manager
2. Create a new developer account and a new app
   - Visit [Register as Play ID developer](https://playid.org/auth/dev) and sign in
   - When creating a new Play ID developer account, the FREE plan is activated for your app (please visit [Plans](https://github.com/hippogamesunity/PlayID/wiki/Plans) for more information)
   - Get `SecretKey` and `ClientId` from the output
   - If you're already a Play ID developer, your configuration will be displayed
   - If you need to register one more app, please email your request to `hippogamesunity@gmail.com`
3. Come up with an unique `Redirect URI Scheme` that will be used to activate your app with **Deep Linking** (for example: `myapp`)
4. Return to Unity and open `PlayId/AppSettings` scriptable object
   - Set `Secret Key` and `Client Id`
   - Clear `RedirectUriWhitelist` and add `[REDIRECT_URI_SCHEME]://oauth2/playid` to `RedirectUriWhitelist` (for example: `myapp://oauth2/playid`)
   - Set `Name`, `Icon` and `RemoteConfig` (optional)
   - Press `Save`
5. Open `PlayId/Resources/AuthSettings` scriptable object, set `Client Id` and `Redirect URI Scheme`
6. Setup **Deep Linking**
   - For **Android**: add `<data android:scheme="[REDIRECT_URI_SCHEME]" />` at the end of `<intent-filter>` of your AndroidManifest.xml (for example: `<data android:scheme="myapp" />`).
   - For **iOS and macOS**: navigate to `Player Settings > Other > Configuration` and add your `Redirect URI Scheme` to `Supported URL schemes`. In Xcode, make sure that the URL scheme is added ([Register your URL scheme](https://developer.apple.com/documentation/xcode/defining-a-custom-url-scheme-for-your-app#Register-your-URL-scheme)).
   - For **Universal Windows Platform**: navigate to `Player Settings > Publishing Settings` and set `Protocol` as your `Redirect URI Scheme`, then enable `InternetClient` in `Capabilities`.
   - For **Windows**: refer to [Settings for Windows](https://github.com/hippogamesunity/PlayID/wiki/Settings-for-Windows) section.
8. Run `Examples` scene and test sign-in

## Integration with other services
- [Integration with Unity Authentication Service](https://github.com/hippogamesunity/PlayID/wiki/Integration-with-Unity-Authentication-Service)

## For users (players)
- [Terms of use](https://github.com/hippogamesunity/PlayID/wiki/Terms-of-use)
- [Privacy policy](https://github.com/hippogamesunity/PlayID/wiki/Privacy-policy)
