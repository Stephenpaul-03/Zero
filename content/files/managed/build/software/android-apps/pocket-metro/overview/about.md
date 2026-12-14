# About Pocket Metro

Pocket Metro serves exported JavaScript bundles and assets to an Android debug build installed on the same phone. Use it to check a UI fix on a device, compare two exports, or share a test bundle with someone who already has a compatible APK.

## How it works

Import an Expo export ZIP, choose the bundle, and tap **Serve**. Pocket Metro starts an HTTP server on the phone’s loopback interface. Tap **Open** to launch the selected debug app. Use **Server Output** to see which files the app requests, and reload the debug app after switching bundles.

Once the ZIP is on your phone, Pocket Metro can serve it offline. Features in the target app may still need an internet connection. This workflow uses static exports and manual reloads. Use the regular Metro development server for Fast Refresh.

## Project links

- [Setup and bundle import](/pages/pocket-metro/setup-guide/)
- [Privacy Policy](/pages/pocket-metro/privacy-policy/)
- [Open Source Licenses](/pages/pocket-metro/open-source-licenses/)
- [Support and feedback](/pages/pocket-metro/support/)
- [Pocket Metro source on GitHub](https://github.com/Stephenpaul-03/Pocket-Metro)
