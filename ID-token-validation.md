### Why do I need to validate ID tokens?
You need to validate all ID tokens on your server unless you know that they came directly from Play ID. For example, your server must verify as authentic any ID tokens it receives from your client apps.

### What is the JSON Web Token structure?
In its compact form, JSON Web Tokens consist of three parts separated by dots (.), which are:
* Header
* Payload
* Signature

Therefore, a JWT typically looks like `xxxxx.yyyyy.zzzzz` (all parts are encoded with `Base64UrlEncoder`).

You can use [JWT.io](https://jwt.io/) to decode and validate ID Tokens. Please note that JWT.io doesn't support loading Play ID public keys, thus it can't validate a signature.

### Header
Play ID Tokens contain the following fields in JWT header (known as claims):
| Claim | Provided| ADescription |
| :--- | :--- | :--- |
| alg | Always |  Signing algorithm. Always RS256 (RSA-SHA256). |
| kid | Always  | Public key ID. |
| typ| Always | Type. Always `JWT`. |

### Payload
Play ID Tokens may contain the following fields in JWT payload (known as claims):
| Claim | Provided| ADescription |
| :--- | :--- | :--- |
| iss | Always | The Issuer Identifier for the Issuer of the response. Always https://playid.org for Play ID tokens. |
| aud | Always  | The audience that this ID token is intended for. It must be the same as Client ID of your application. |
| sub | Always | An identifier for the user, unique among all Google accounts and never reused. |
| name | Always | The user's full name, in a displayable form. |
| email | Always | The user's email address. For some platforms (X, Telegram), `@username` may be present instead of email. |
| plat | Always | Platforms linked with the user account. Has integer value that represents an enumeration can be treated as a bit field (refer to `Platform` enum). |
| iat | Always | The time the ID token was issued. Represented in Unix time (integer seconds). |
| exp | Always | Expiration time on or after which the ID token must not be accepted. Represented in Unix time (integer seconds). |
| state | Always | An unique string originally used for OAuth request. |

### Signature
Validation of an ID token requires several steps:
1. Verify that the ID token is properly signed by the issuer. Tokens issued by Play ID are signed using one of the certificates found at the URI specified in the `jwks_uri` metadata value of the [Discovery document](https://playid.org/.well-known/openid-configuration).
2. Verify that the value of the `iss` claim in the ID token is equal to `https://playid.org`.
3. Verify that the value of the `aud` claim in the ID token is equal to your app's client ID.
4. Verify that the expiry time (`exp` claim) of the ID token has not passed (represented in Unix time seconds).
5. Optionally, you can verify `state` (it should be the same as the one used for OAuth).

If you want to implement ID token validation on your backend, you can use C# code samples from our asset. Just explore `JWT.cs` class.
```csharp
var jwt = new JWT(user.TokenResponse.IdToken);

jwt.ValidateSignature(PlayIdServices.Instance.Auth.SavedUser.ClientId)
```
