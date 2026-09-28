# Privacy Policy

**Effective Date: September 28, 2026**

Play ID ("we," "our," or "us") provides a unified identity federation and backend service for game developers using the Unity engine. This Privacy Policy explains how we collect, use, store, share, and protect user data when players authenticate through the Play ID ecosystem using third-party OAuth and Identity Providers (including Google, Apple, Telegram, Discord, Steam, and others).

---

### Data Accessed

Play ID acts as an intermediary federation provider. We do not support traditional username/password registrations. Instead, we authenticate users exclusively via trusted third-party OAuth providers.

When a player chooses to authenticate using a third-party account, Play ID requests access to the absolute minimum necessary scopes (basic profile information). We access and collect:
*   **User Identity:** Your unique account identifier provided by the platform (including your unique identifier from OAuth providers like Google, Apple, Telegram, etc.).
*   **Profile Information:** Your public display name, profile picture URL, and verified email address (when available and authorized by the identity provider).
*   **Platform Authentication Tokens:** Temporary OAuth access and refresh tokens provided by the Identity Provider (including Google OAuth tokens) to verify your identity.

---

### Data Usage

We process the accessed user data strictly to deliver cross-platform identity services and core gaming infrastructure. Specifically, this data is used to:
*   **Generate Play ID Profiles:** Create a centralized, unique internal Play ID account mapping your third-party identity to a cross-platform gaming profile.
*   **Issue Internal Tokens:** Generate our own secure access tokens, refresh tokens, and Play ID Identity Tokens (ID Tokens). These custom tokens are securely returned to the client game application via deep-linking.
*   **Deliver Game Services:** Enable core backend features linked to your Play ID profile, including cloud saves, achievements, leaderboards, remote configurations, and game analytics.

**Google API Policy Compliance:** For users authenticating via Google, our use and transfer of information received from Google APIs to any other app will adhere to the [Google API Services User Data Policy](https://google.com), including the **Limited Use requirements**. We do not use third-party user data for advertising, profiling, or tracking across unrelated services.

---

### Data Sharing

We respect your privacy and enforce strict boundaries regarding data transmission:
*   **Token Isolation:** Original platform authentication tokens (including Google, Apple, or Telegram OAuth tokens) are securely contained within the Play ID backend and **are never transmitted** to the client game applications or external SDKs.
*   **Game-Specific Access:** When you log into a game via Play ID, only your generated Play ID profile data (such as display name, custom Play ID token, and email if authorized) is made accessible to that specific game developer to maintain your gameplay state.
*   **No Commercial Sharing:** We do not sell, rent, or share personal data or third-party user data with any third-party marketing companies, advertisers, or data brokers.

---

### Data Storage & Protection

We employ modern, industry-standard security measures to safeguard your information:
*   **Encryption in Transit:** All communication between the game client, Play ID servers, and identity provider APIs (including Google APIs) is strictly encrypted using secure cryptographic protocols (HTTPS/TLS).
*   **Secure Infrastructure:** Original platform tokens and identifiers are kept on secure, restricted cloud servers and are encrypted at rest.
*   **Developer Isolation:** Since client applications only receive custom Play ID tokens, your raw identity provider credentials remain completely isolated and safe from potential client-side data leaks.

---

### Data Retention & Deletion

We keep your account mapping and linked game data active only as long as your Play ID account exists.

*   **Account Deletion Rights:** Players have full control over their personal data and can request the permanent deletion of their account at any time.
*   **How to Delete Your Account:** To initiate deletion, visit our dedicated secure deletion page: [https://playid.org](https://playid.org). On this page, you will be prompted to authenticate using the same third-party identity provider (including Google, Apple, Telegram, etc.) associated with the account you wish to remove. This authentication acts as secure confirmation of your identity, and the deletion will be processed immediately upon sign-in.
*   **Consequences of Deletion:** Executing an account deletion will result in the immediate and irreversible destruction of your Play ID account. This includes removing your third-party account linkage (including Google account linkage) and wiping all associated cross-platform cloud saves, leaderboard entries, unlockable achievements, and custom configurations across all connected games.
