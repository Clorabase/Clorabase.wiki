The In-App Update feature is specifically designed for Android applications that are not distributed via the Google Play Store. It provides a seamless way to notify your users about new versions and ensure they are always running the latest code directly from your GitHub repository.

## 🚀 Enabling Updates

To start the update check, you only need one line of code in your main activity. This method automatically handles the background fetching and version comparison.


```java
// Check for updates and show the update flow if a new version is found
clorabase.initInAppUpdate(this);
```

## 🛠️ Update Modes

Clorabase supports two distinct update behaviors depending on how critical the new version is:

-   **Flexible (`flexible`)**: A non-intrusive update prompt. Users can choose to "update" immediately or "later" and continue using the app. The dialog is cancelable.
    
-   **Immediate (`urgent`)**: Forced update for critical patches. The app informs the user that the current version has expired. The dialog is not cancelable, and users must either update or "exit" the application.
    

## ⚙️ Version Configuration

For the update system to work, you must host a `version.json` file in your GitHub repository at the following path: `{project}/updates/{your.package.name}/version.json`.

**Example JSON Structure:**


```json
{
  "code": 2,
  "downloadUrl": "https://example.com/app-v2.apk",
  "mode": "urgent"
}
```

## 🔍 How it Works

1.  **Version Check**: The library fetches the `version.json` from your repository.
    
2.  **Comparison**: It compares the `code` field from the JSON with the `versionCode` defined in your app's `PackageManager`.
    
3.  **Prompt**: If the remote `code` is greater than the current version, it triggers the UI on the main thread.
    
4.  **Download**: When the user clicks "update," they are redirected to the `downloadUrl` via the system browser.
    

## 💡 Development Tips

-   **Version Tracking**: Always ensure your `versionCode` in `build.gradle` matches what you expect to deploy.
    
-   **Direct APK Links**: Use a direct download link for the `downloadUrl` to make the update process as fast as possible for the user.
    
-   **Error Handling**: If the network is unavailable or the configuration file is missing, the library will fail silently or show a Toast message to prevent app crashes.