# Pocket Metro setup guide

## Install both apps

1. Install Pocket Metro on an ARM64 Android device. If you need a test build, run the [Android APK workflow](https://github.com/Stephenpaul-03/Pocket-Metro/actions/workflows/template-apk.yml) and download the `pocket-metro-android-arm64` artifact from the completed run.
2. Install a launchable debug build of your target app on the same phone. An Expo development build with the dev launcher is the simplest option. The APK needs the native modules used by the JavaScript export.

## Export and package the bundle

Run the following commands in your target Expo project using a shell with `zip` installed. Start with a fresh output directory and ZIP filename.

```sh
npx expo export --platform android --no-bytecode --dump-assetmap --output-dir dist
npx expo config --json --type public > dist/app.config.json
(cd dist && zip -r ../update.zip .)
```

The ZIP needs the Android JavaScript file, `metadata.json`, `assetmap.json`, and the referenced assets. Keep the export’s internal folder structure. Copy the ZIP to the phone or make it available through Android’s file picker.

To open the Expo dev launcher directly, add an optional `pocket-metro.json` to the export folder before zipping it. Replace the example values with the APK’s package name, registered scheme, commit hash, and export timestamp.

```json
{
  "package": "com.example.debugapp",
  "scheme": "example",
  "gitSha": "a1b2c3d",
  "createdAt": "2026-12-15T00:00:00Z"
}
```

## Serve and open

1. Choose your target under **Debug app**.
2. Tap **Add bundle** and select the ZIP. Tap its row in **Bundles** to make it active.
3. Tap **Serve**, then **Open**. If the launcher asks for a URL, use `http://127.0.0.1:<port>` with the port shown in the server status. For a compatible plain React Native debug build, set its development server address to `127.0.0.1:<port>` and reload.
4. To compare exports, select another bundle and reload the debug app. When you finish testing, tap **Stop**. You can also stop the server from its Android notification when notifications are enabled.

Pin bundles you want to keep. Pocket Metro retains up to ten unpinned bundles per target app, in addition to pinned bundles.

If the target app or bundle fails to load, see [Support and feedback](/pages/pocket-metro/support/).
