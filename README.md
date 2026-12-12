# Taha Voice

Taha Voice is an independently branded Android voice client based on the open-source TS3X Client project. It is designed to connect to TeamSpeak 3 and TeamSpeak 6 voice servers.

## Current capabilities inherited from the upstream project

- Connect to TS3 and TS6 voice servers using saved server profiles, passwords and client identities.
- Resolve hostnames, DNS/SRV and TSDNS addresses.
- Browse server channels and participants.
- Voice communication with microphone mute, output mute, Push-to-Talk and participant volume controls.
- Background voice sessions using an Android foreground service and persistent notification.
- Channel chat, private messages, avatars and server information.
- Additional user and group management subject to server permissions.

Compatibility is subject to server configuration and the upstream project's documented limitations. This is not an official TeamSpeak application and is not affiliated with or endorsed by TeamSpeak Systems.

## Build APK automatically with GitHub

1. Create a GitHub repository and upload the **contents** of this project ZIP to its root.
2. Use `main` as the default branch.
3. Ensure GitHub Actions are enabled. The workflow requires repository `contents: write` permission to create Releases. If organization policy blocks this permission, enable it in repository Settings → Actions → General.
4. Push a commit to `main`. GitHub Actions runs tests, lint and APK builds.
5. On `main`/`master`, the workflow automatically creates a GitHub Release and attaches two APKs:
   - `TahaVoice-*-debug.apk`: debug-signed and directly installable for testing.
   - `TahaVoice-*-release-unsigned.apk`: unsigned release output; not directly installable until signed with your own private signing key.

You can also start the workflow manually from the Actions tab. Manual runs on the default branch also publish a Release.

## Install on Android

Download the `debug.apk` asset from the latest GitHub Release, install it, and grant microphone and notification permissions when requested. For reliable background audio, allow unrestricted background activity in the phone's battery settings.

## Build requirements

- JDK 17
- Android SDK API 35
- Android Build Tools 34.0.0
- Gradle Wrapper 8.9

Local commands:

```bash
./gradlew :protocol:test :ts3j:test :app:lintDebug
./gradlew :app:assembleDebug
./gradlew :app:assembleRelease
```

The application ID is `com.tahavoice.client`. The source namespace remains `com.morsen.ts3xclient` to preserve the upstream source package and avoid unnecessary invasive refactoring.

## Project attribution and license

This project is a modified derivative of **TS3X Client**. The upstream project and bundled components retain their original licenses, copyright notices and attribution. The original TS3X Client code is licensed under Apache License 2.0; see `LICENSE`, `NOTICE`, `ts3j/LICENSE` and `ts3j/UPSTREAM.properties`.

Changes in this derivative include the Taha Voice application branding, application ID, launcher icon, Android theme bar colors, version metadata and automated GitHub Release workflow. No upstream license or third-party notice is replaced by this rebranding.

TeamSpeak is a trademark of its respective owner. Taha Voice is an independent project.
