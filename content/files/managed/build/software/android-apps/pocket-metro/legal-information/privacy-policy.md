# Privacy Policy

This policy describes how Pocket Metro, published by Stephen Paul, handles data. For privacy questions, [email Stephen Paul](mailto:stephenpaul4040@gmail.com).

## Data handled on your device

- **Installed apps.** Pocket Metro queries Android for installed apps to find launchable debug builds. It uses their package names, labels, versions, and icons in the app picker and to launch the target you select. It stores the selected package name locally.
- **Imported bundles.** When you select a ZIP in Android’s file picker, Pocket Metro reads it and stores the extracted JavaScript, assets, and metadata in the app’s local storage. It remembers bundle names, active and pinned selections, and the last selected file location for each target. Your chosen [document provider](https://developer.android.com/training/data-storage/shared/documents-files) may retrieve files from its own service.
- **Preferences and notifications.** The app stores your appearance preferences and whether it has shown its notification prompt. If allowed, Android notifications show which app is being served and let you stop the server.

Pocket Metro has no account system, analytics, or app-operated cloud sync. It does not upload imported bundles or installed-app information to the developer.

## Local server and logs

Pocket Metro serves the selected bundle on the phone’s loopback interface. Apps on the same phone can reach it while the server is running. The target debug app may make its own network requests.

Recent server activity, including supported debug-client messages, is kept in memory and shown in **Server Output**. Tap **Clear** to empty that view. Server messages may also appear in Android’s system logs. Copied output goes to the device clipboard.

## Retention and removal

**Delete bundle** removes Pocket Metro’s extracted copy once the undo period ends. Clearing the app’s storage or uninstalling it removes the local copy of its data. Android may back up and restore eligible app data according to your device settings. See [Android Auto Backup](https://developer.android.com/identity/data/autobackup).

## Links and support

When you open documentation, the page loads in your browser. [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection) logs visitor IP addresses for security purposes. If you email the developer, the developer receives your email address and the information you choose to send. GitHub issues are public.
