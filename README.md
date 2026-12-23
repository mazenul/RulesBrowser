# Rules Browser

A small Android browser where your own rules control privacy. Written in Kotlin on top of the system WebView.

## Features

| Area | Rules |
| --- | --- |
| Scripting and content | JavaScript on or off, pop-up blocking, location blocking. Camera and microphone are always denied |
| Cookies and storage | Block all or only third-party cookies, disable the cache, wipe everything on exit, clear now |
| Network | Force HTTPS, block third-party requests, your own domain blocklist, Do Not Track and Global Privacy Control, custom user agent |
| Browsing | Home page and search engine |

Mixed content is always blocked. Blocking a domain also blocks its subdomains.

## Build and run

1. Open this folder in Android Studio (Koala or newer) and let Gradle sync.
2. Run the app on a device or emulator with Android 8.0 (API 26) or newer.
3. Tap the rules button next to the address bar to open **My Rules**.

GitHub Actions also builds a debug APK on every push. Open the latest run under **Actions** and download `rules-browser-apk`.

## Project structure

| Path | Purpose |
| --- | --- |
| `MainActivity.kt` | Browser screen, navigation and rule enforcement |
| `Rules.kt` | Reads the saved rules |
| `SettingsActivity.kt` | The My Rules screen |
| `app/src/main/res/xml/rules.xml` | List of all rules |

The Kotlin files are in `app/src/main/java/com/sadit/rulesbrowser/`.

## Add your own rule

1. Add a preference to `rules.xml`.
2. Expose it in `Rules.kt`.
3. Enforce it in `MainActivity.kt`, in `applyRules()`, `navigate()` or `shouldInterceptRequest()`.

## Limitations

- The app uses the system Chromium engine through WebView. There are no tabs or extensions yet.
- Rules apply inside this app only. It can be set as the default browser for http and https links.
- Third-party blocking compares the last parts of the domain name, so it is approximate.
- Third-party blocking and the blocklist only cover requests that WebView reports. Page loads sent with POST bypass `shouldOverrideUrlLoading`, which is an Android limitation.

## Changes

See [CHANGELOG.md](CHANGELOG.md) for what changed and why.

## License

[MIT](LICENSE)
