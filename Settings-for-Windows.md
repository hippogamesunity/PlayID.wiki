Unity doesn't support Deep Linking for Windows (UNITY_STANDALONE_WIN). The asset provides `Deep Linking Agent` that will activate your app with Deep Linking.

* You should enable `Resolution and Presentation > Force Single Instance` in `Player Settings` to use this option. The app will register `URL Protocol` in Registry and create `Deep Linking Agent` that will bypass an auth code to the app. The app will be resumed automatically after performing sign-in.	
* `Other Settings > Api Compatibility Level = .NET Framework` should be set because Registry is available in this API only.
