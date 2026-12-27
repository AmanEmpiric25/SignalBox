# Manual QA checklist

Use this checklist before merging changes that affect notification handling. Run it on a real device or emulator with notification access granted.

## Setup

- [ ] Install a fresh build and complete onboarding.
- [ ] Grant notification access when prompted.
- [ ] Send test notifications from at least two different apps.

## Core flows

- [ ] New notifications appear in the app without a restart.
- [ ] Tapping a notification opens the expected screen.
- [ ] Dismissing a notification updates the list and any counts.
- [ ] Search and filters return the expected notifications.
- [ ] Rules or categories apply to new notifications as configured.

## Edge cases

- [ ] Revoke notification access and confirm the app explains how to restore it.
- [ ] Restart the device and confirm stored notifications still load.
- [ ] Rotate the device and confirm no content is lost.
- [ ] Test with dark mode and with larger system font sizes.

## Recording results

Note the device, Android version, app version, and any failed step with a screenshot. Link the completed checklist in the pull request.
