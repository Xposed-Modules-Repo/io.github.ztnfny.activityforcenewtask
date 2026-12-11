# ActivityForceNewTask

Keep apps in separate tasks when opening content from another app, making it easier to switch between them in Recents.

Android apps can launch another app’s activity inside their own task. ActivityForceNewTask adds `FLAG_ACTIVITY_NEW_TASK` to eligible launches so the destination can open in its own task. Launches expecting a result and launches within the same app are left unchanged.

## Features

- Force eligible activities opened by another app into a separate task.
- Choose whitelist or blacklist mode to control which activities are affected.
- Use optional activity logging to identify components for your filters.
- Disable the module’s behavior from its settings.

## Requirements

- Android 8.0 or newer (the module’s minimum SDK; actual support also depends on your framework and ROM).
- A modern Xposed framework, such as Vector, implementing libxposed API 102 with system-server hooks and remote preferences.
- Legacy Xposed API 82 is no longer supported.

The module hooks internal Android framework classes. Compatibility depends on your Android version and ROM; the minimum SDK does not guarantee compatibility with every device.

## Installation

1. Download and install the APK from [Releases](https://github.com/ztNFny/ActivityForceNewTask/releases).
2. Enable the module in your Xposed manager and select **System Framework** as its scope.
3. Open the module’s settings to configure filters and publish settings to the framework.
4. Reboot your device to load the system-server hook.

Forcing a new task can change app navigation or break some workflows. Use the activity filters to exclude affected components.

## Source and support

- [Source code](https://github.com/ztNFny/ActivityForceNewTask)
- [Report an issue](https://github.com/ztNFny/ActivityForceNewTask/issues) — include your Android version, ROM, framework version, steps to reproduce, and relevant framework logs.
- [Original XDA discussion](https://forum.xda-developers.com/showthread.php?t=2646504)
