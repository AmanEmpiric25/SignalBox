# Manual QA checklist

Use this checklist on a real Android device or emulator before opening a pull request that touches notification behaviour. It complements `TESTING.md`.

## Setup

- [ ] Note the device model and Android version.
- [ ] Grant notification access when the app asks for it.
- [ ] Send test notifications from at least two different apps.

## Core flows

- [ ] New notifications appear in the inbox with the right app name and time.
- [ ] Marking a notification as read updates the inbox and the unread count.
- [ ] Snoozing hides the notification until the chosen time.
- [ ] A reminder fires at the scheduled time and opens the right screen.
- [ ] Priority rules move matching notifications to the expected group.
- [ ] Search finds notifications by app name and by text.

## Edge cases

- [ ] Denying notification access shows a clear message instead of a blank screen.
- [ ] Revoking access in system settings is handled on the next launch.
- [ ] A notification with no title or no body does not break the list.
- [ ] Data survives closing and reopening the app.

## Reporting

Record the device, Android version, steps taken, and a screenshot or screen recording for anything that fails.
