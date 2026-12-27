# Frequently asked questions

## What is SignalBox?

SignalBox is an Android app built with Flutter that captures notifications from other apps, keeps a searchable local history, groups them by app and priority, and shows which apps interrupt you most.

## Is SignalBox a finished product?

No. It is an open source collaboration and learning project. The README explains that some bugs and unfinished features are deliberately seeded for contributors, and lists them in `docs/SEEDED_BUGS.md` and `docs/MISSING_FEATURES.md`.

## Does SignalBox upload my notifications?

No. SignalBox is local first. Notification history is stored on the device in SQLite, and there is no backend to send it to.

## Which platforms are supported?

Android is the target platform, because capture uses an Android `NotificationListenerService`. The repository contains Flutter platform folders, but notification capture depends on Android APIs.

## Why are notifications not being captured?

Check that notification access is granted to SignalBox in Android settings, that the app has not been force stopped, and that battery optimisation is not preventing the listener service from running. Then post a test notification and check the inbox again.

## How do I build and test it?

Install Flutter, fetch dependencies with `flutter pub get`, run the app on an Android device or emulator with `flutter run`, and run `flutter test` plus `flutter analyze` before opening a pull request.

## How do I contribute?

Read `CONTRIBUTING.md`, pick a tracked issue, reproduce it, fix it, add a regression test where the change is testable, and open a pull request that links the issue.

## Where do I report a problem?

Open an issue with your Android version, device model, SignalBox version or commit, steps to reproduce the problem, expected behaviour, actual behaviour, and screenshots with private notification content removed.
