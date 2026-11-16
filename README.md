# Screen Awake — releases

Public APK downloads of **Screen Awake**: an Android app that keeps the screen on, always or only while the apps you picked are in front, with a floating button and two Quick Settings tiles. It changes no system setting: turn it off and your normal screen timeout is back.

**[Download the latest APK](https://github.com/il90il90/ScreenAwake-releases/releases/latest/download/ScreenAwake.apk)** · [All versions](https://github.com/il90il90/ScreenAwake-releases/releases)

The easiest way to install it and keep it up to date is [Israel App Manager](https://github.com/il90il90/israel-app-manager), which lists all of my apps.

## How a release gets here

The source code lives in a private repository. After each release there, its *Public release* workflow checks that the APK is signed with the key whose fingerprint is in [`signing-cert.sha256`](signing-cert.sha256) and copies it here, so the links above always point at the newest one.

A release can also be handed in by pushing a signed APK and a `release.json` to the `release-inbox` branch; the *Publish release* workflow here makes the same check and creates the release.
