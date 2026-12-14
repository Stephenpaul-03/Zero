# Support and feedback

## Troubleshooting

- **Target app missing.** Install a launchable Android debug build on the same phone. Look for its application ID in the **Debug app** picker.
- **Bundle import fails.** Re-export for Android with `--no-bytecode` and `--dump-assetmap`. Check that the ZIP contains `metadata.json`, `assetmap.json`, the Android JavaScript bundle, and every referenced asset. See the [setup guide](/pages/pocket-metro/setup-guide/).
- **Launcher opens without the bundle.** Tap **Serve**, then use the port shown in the server status to enter the localhost URL in the launcher. Check **Server Output** for manifest, bundle, and asset requests.
- **The app crashes after the bundle loads.** Check that the bundle and installed APK use compatible native dependencies. Rebuild the target APK if the export requires native modules or configuration the installed build lacks.
- **Server notification is missing.** Open Pocket Metro’s **Settings → Permissions → Server notifications** and review the permission and notification channel in Android settings.

## Report a bug or suggest a feature

For a bug, include the Pocket Metro version, Android version, target build type, steps to reproduce, and relevant lines from **Server Output**. GitHub issues are public. Remove tokens, personal information, and private paths from your report.

[Browse issues](https://github.com/Stephenpaul-03/Pocket-Metro/issues) · [Report a bug](https://github.com/Stephenpaul-03/Pocket-Metro/issues/new?title=Bug%3A%20) · [Suggest a feature](https://github.com/Stephenpaul-03/Pocket-Metro/issues/new?title=Feature%20request%3A%20)

For a security issue, follow [Pocket Metro’s private reporting instructions](https://github.com/Stephenpaul-03/Pocket-Metro/blob/main/SECURITY.md).

## Support the project

Share Pocket Metro with another Android developer, [star it on GitHub](https://github.com/Stephenpaul-03/Pocket-Metro), or read the [contribution guide](https://github.com/Stephenpaul-03/Pocket-Metro/blob/main/CONTRIBUTING.md).
