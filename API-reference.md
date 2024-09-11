## Initialize
To start using Play ID, use `PlayIdServices.Instance` singleton. Alternatively, you can create an instance of `PlayIdServices` manually. The constructor will load `AuthSettings` (Scriptable Object) from Resources.

#### Examples
```csharp
var playId = PlayIdServices.Instance;
// or
var playId = new PlayIdServices();
```

## Sign-in
If the user is not signed in, it will be redirected to [Play ID Sign-In](https://playid.org/auth) page using a default system browser. If the user was previously signed in, an instance of `User` will be returned (the access token will be refreshed automatically if expired). Later, you can also access the user with `PlayIdServices.Instance.Auth.SavedUser`. 

```csharp
public void SignIn(Action<bool, string, User> callback, Platform platforms = Platform.Any, bool caching = true)
```

#### Arguments
- `callback` returns `success`, `error` and `user`.
- `platforms` specifies platforms available on [Play ID Sign-In](https://playid.org/auth) page (e.g. Google, Apple). When the only platform is set, the user is redirected directly to the platform sign-in page (Play ID platform selection is skipped). `Platform` enumeration has `[Flags]` attribute and can be treated as a bit field (that is, a set of flags).
- `caching` specifies if a previous sign-in result should be returned (if exists) without requesting new user data. If the access token is expired, it will be refreshed automatically anyway.

#### Examples
```csharp
PlayIdServices.Instance.Auth.SignIn(OnSignIn);
// or
PlayIdServices.Instance.Auth.SignIn(OnSignIn, platforms: Platform.Google);
// or
PlayIdServices.Instance.Auth.SignIn(OnSignIn, platforms: Platform.Google | Platform.Apple | Platform.Facebook, caching: false);

private void OnSignIn(bool success, string error, User user)
{
    Debug.Log(success ? user.Name : error);
}
```

## Sign-out
When the user performs sign-out, `PlayIdServices.Instance.SavedUser` will be deleted. Optionally, you can set `revokeAccessToken` to revoke `access token`.
```csharp
public void SignOut(bool revokeAccessToken)
```

#### Examples
```csharp
PlayIdServices.Instance.Auth.SignOut(revokeAccessToken: true);
```

## ID token validation
`ID token` (JWT) is returned as a part of `TokenResponse` instance (`TokenResponse.IdToken`). Please refer to [ID token validation](https://github.com/hippogamesunity/PlayID/wiki/ID-token-validation) section.

#### Examples
```csharp
var jwt = new JWT(user.TokenResponse.IdToken);

jwt.ValidateSignature(PlayIdServices.Instance.Auth.SavedUser.ClientId);
```

## Access token
Play ID `access token` is returned as a part of `TokenResponse` instance (`TokenResponse.AccessToken`). It's required to make calls to Play ID API with `Bearer Authorization`. By default, `access token` is valid for 7200 seconds.

#### Examples
```csharp
var accessToken = user.TokenResponse.AccessToken;
```

## Refresh access token
When Play ID `access token` is expired, you can refresh it with `refresh token`.
```csharp
public void RefreshAccessToken(Action<bool, string, TokenResponse> callback)
```
#### Examples
```csharp
PlayIdServices.Instance.Auth.RefreshAccessToken(OnRefreshAccessToken);

void OnRefreshAccessToken(bool success, string error, TokenResponse tokenResponse)
{
    Debug.Log(success ? tokenResponse.AccessToken : error);
}
```

## Revoke access token
When Play ID `access token` is no longer needed, you can revoke it. `PlayIdServices.Instance.SavedUser` will be kept in this case.

```csharp
public void RevokeAccessToken(string accessToken)
```

#### Examples
```csharp
PlayIdServices.Instance.Auth.SignOut(revokeAccessToken: true);
PlayIdServices.Instance.Auth.RevokeAccessToken(PlayIdServices.Instance.Auth.SavedUser.TokenResponse.AccessToken);
```

## Linking accounts
You can link multiple accounts to one user. For example, if the user is already signed in with Google, you may also want to link his Apple of Facebook account. To do this, you can navigate users to the sign-in screen. Platforms where the user is already signed in will be hidden. Optionally, you can specify which platforms will be available for linking.
```csharp
public void Link(Action<bool, string, UserInfo> callback, Platform platforms = Platform.Any)
```
#### Examples
```csharp
PlayIdServices.Instance.Auth.Link(OnLinkPlatform);    
// or
PlayIdServices.Instance.Auth.Link(OnLinkPlatform, Platform.Facebook);             

void OnLinkPlatform(bool success, string error, User user)
{
    Debug.Log(success ? $"{user.Platforms}" : error);
}
```

## Uninking accounts
You can unlink a platform account from a user. For example, if the user is already signed in with both Google and Apple, and you want to unlink his Apple account.
```csharp
public void Unlink(Action<bool, string, User> callback, Platform platform)
```

## Account deletion
Users can delete their accounts by visiting https://playid.org/auth/delete. This will result complete Play ID account deletion including all data related to other apps: linked accounts, saved games, leaderboards, achievements. You can make a button inside your app that will execute the following code:
```csharp
Application.OpenURL("https://playid.org/auth/delete");
```

## Remote Config
To use this API, you should create app configuration. Just open your `AppSettings` (Scriptable Object), set `Remote Config` and press `Save`.
`RemoteConfig` instance is available as a part of `PlayIdServices` instance (`PlayIdServices.Instance.RemoteConfig`).
- Data size limit is 1024 bytes
- Users don't need to be authorized to get app configuration

| Method | Arguments | Description |
| :--- | :--- | :--- |
| `Load` | Action<bool, string, string> `callback` | Loads remote configuration. |

#### Examples
```csharp
PlayIdServices.Instance.RemoteConfig.Load(OnLoadRemoteConfig);

void OnLoadRemoteConfig(bool success, string error, string remoteConfig)
{
    Output.text = success ? remoteConfig : error;
}
```

## Cloud Saves
To use this API, the user should be signed in and have a valid access token. When the user performs `SignIn`, `CloudSaves` instance becomes available as a part of `User` instance (`user.CloudSaves`). Alternatively, you can create a new instance of `CloudSaves` and pass a valid access token to the constructor (available as `PlayIdServices.Instance.SavedUser.TokenResponse.AccessToken`).
- Data size limit is 4096 bytes (1 record per 1 user per 1 app)

| Method | Arguments | Description |
| :--- | :--- | :--- |
| `Save` | byte[] `data`, Action<bool, string> `callback` | Saves string `data` to cloud storage. |
| `Save` | string `data`, Action<bool, string> `callback` | Saves byte[] `data` to cloud storage. |
| `Load` | Action<bool, string, byte[]> `callback` | Loads byte[] `data` from cloud storage. |
| `LoadString` | Action<bool, string, string> `callback` | Loads string `data` from cloud storage. |

#### Examples
```csharp
// Ensure that the user is signed in and the access token is not expired.
var data = new { progress = 10, timestamp = DateTime.UtcNow };
var json = JsonConvert.SerializeObject(data);

user.CloudSaves.Save(json, OnSave);

void OnSave(bool success, string error)
{
    Debug.Log(success ? "Saved!" : error);
}

user.CloudSaves.LoadString(OnLoad);

void OnLoad(bool success, string error, string data)
{
    Debug.Log(success ? data : error);
}
```

## Leaderboards
To use this API, you should create leaderboards. Just open your `AppSettings` (Scriptable Object), set `Leaderboards` (max 8 IDs) and press `Save`.
To report scores, users should be authorized. `Leaderboards` instance is available as a part of `User` instance (`user.Leaderboards`).
The are 2 ways to load scores:
- if the user is not authorized, you can call `Leaderboards.LoadScores` (static method)
- if the user is authorized, you can call `user.Leaderboards.LoadScores_`
  
| Method | Arguments | Description |
| :--- | :--- | :--- |
| `ReportScore` | string `leaderboardId`, long `score`, Action<bool, string> `callback` | Reports leaderboard score. |
| `LoadScores_` | string `leaderboardId`, int `top`, int `period`, List<int> `friends`, Action<bool, string, List<Score>> `callback` | Returns `top` leaderboard scores for `period` days. You can force include `friends` even if they are not in `top`. |
| `LoadScores` (static) | string `leaderboardId`, int `top`, int `period`, List<int> `scope`, Action<bool, string, List<Score>> `callback` | Returns `top` leaderboard scores for `period` days. `scope` is a list of users that should be guaranteed included to scores. Use this method if the user is not authorized. |

#### Examples
```csharp
user.Leaderboards.ReportScore("gold", Random.Range(0, 10000), OnReport);

void OnReport(bool success, string error)
{
    Output.text = success ? "Score reported!" : error;
}

var scope = new List<int>(); // A list of users that should be guaranteed included to scores.

Leaderboards.LoadScores("gold", 10, 90, scope, OnLoadScores);
user.Leaderboards.LoadScores_("gold", 10, 90, scope, OnLoadScores);

void OnLoadScores(bool success, string error, List<Score> scores)
{
    Output.text = success ? string.Join('\n', scores.Select(i => $"#{i.Position} - {i.UserName} - {i.Value}")) : error;
}
```

## Internal data
In rare cases you may want to receive platform specific data with `Internals` service available for authorized users (`user.Internals`). For example, you can get user info JSON originally returned by Google or ID tokens / JWT (don't confuse it with Play ID tokens). To use this API, the user should be signed in and have a valid access token.
- if the user is not authorized, perform sign-in and specify the target platform with `PlayIdServices.Instance.Auth.SignIn(OnSignIn, platforms: Platform.[PLATFORM])`)
- if the user is authorized, ensure that it has the target platform `user.UserInfo.Platforms.HasFlag(Platform.[PLATFORM])`
- ensure that Play ID access token is NOT expired `user.TokenResponse.Expired` (otherwise, call `user.RefreshAccessToken`)

| Method | Arguments | Description |
| :--- | :--- | :--- |
| `RequestUserInfoForPlatform` | Platform `platform`, Action<bool, string, string> `callback` | Returns original user info for the selected platform. It may contain additional information about the user. |
| `RequestIdTokenForPlatform` | Platform `platform`, bool `refresh`, Action<bool, string, string> `callback` | Returns an original ID token (JWT) for the selected platform. For Google and Apple only: if ID token is expired and `refresh` is TRUE, it will be refreshed automatically. |

#### Examples
```csharp
// Ensure that the user is signed in with the selected platform and the access token is not expired.
user.Internals.RequestUserInfoForPlatform(Platform.Google, OnGetUserInfo);

void OnGetUserInfo(bool success, string error, string userInfo)
{
    Debug.Log(success ? userInfo : error);
}

user.Internals.RequestIdTokenForPlatform(Platform.Apple, OnGetIdToken);

void OnGetIdToken(bool success, string error, string idToken)
{
    Debug.Log(success ? idToken : error);
}
```