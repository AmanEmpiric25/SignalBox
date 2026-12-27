# Troubleshooting

This page covers the problems people most often hit when building SignalBox or testing discovery and chat. For the feature list and commands, see the [README](../README.md).

## The app does not build

Check the requirements first: Flutter 3.35.6 or newer with Dart 3.9.2 or newer, and an Android or iOS device. Then fetch dependencies again:

```bash
flutter pub get
flutter run
```

If the build still fails, include the full output of `flutter doctor -v` and the first build error in your report. On iOS, confirm that the Xcode project opens and that signing is configured for your team before reporting a signing error as an app bug.

## Devices do not discover each other

- Put both devices on the same Wi-Fi network. SignalBox uses mDNS and Bonjour for discovery, and many guest networks and access points block multicast between clients.
- Grant the local network permission when the system asks. On iOS, check the permission in Settings if you dismissed the prompt.
- Keep both devices awake and in the foreground while testing discovery.
- Note whether the device appears in the list but chat fails, or whether it never appears at all. Those are different problems.

## Chat connects but messages do not arrive

Check that both devices are running the same build, then restart the app on both devices and reconnect. Note whether text, images or voice notes are affected, and whether the problem happens in both directions. Do not share private message contents in an issue; a short test message is enough.

## Calls or voice notes have no audio

Grant microphone permission and test with the device speaker rather than a Bluetooth headset first. Note the device model, operating system version and whether the other side hears you. For video calls, also note whether the camera preview works before the call connects.

## AI features do not respond

The AI features use an on-device LiteRT-LM model, so the first use can take longer while the model is prepared. Note the device model and available storage, and whether the problem affects Smart Replies, summaries, translation or all of them. Never paste private chat contents into an issue to demonstrate an AI problem.

## Still stuck

Open an issue with your device model, operating system version, Flutter version for local builds, the SignalBox commit or release, what you expected, what happened instead and the steps that reproduce it. For security problems, follow [SECURITY.md](../SECURITY.md). To contribute, read [CONTRIBUTING.md](../CONTRIBUTING.md).
