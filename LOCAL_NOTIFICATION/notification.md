# Flutter Local Notifications - Android Setup

## Overview
`flutter_local_notifications` plugin provides local and scheduled notifications for Flutter apps on Android.

## Required Permissions (Android 15 and below)

### Basic Permissions (Always Required)
```xml
<!-- In android/app/src/main/AndroidManifest.xml -->
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<uses-permission android:name="android.permission.VIBRATE" />
```

### Android 13+ (API 33+) - Notification Permission
```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

### Schedule Exact Alarms (Android 12+ / API 31+)
```xml
<uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" />
<uses-permission android:name="android.permission.USE_EXACT_ALARM" />
```

### Foreground Service (if using foreground notifications)
```xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
```

## SDK Requirements

### Minimum SDK
- **minSdkVersion**: 21 (Android 5.0)

### Compile SDK
- **compileSdkVersion**: 34 (Android 14)
- **targetSdkVersion**: 34

```gradle
// In android/app/build.gradle
android {
    compileSdkVersion 34
    
    defaultConfig {
        minSdkVersion 21
        targetSdkVersion 34
    }
}
```

## Timezone Configuration

### Required for Scheduled Notifications
Timezone handling is **essential** for accurate scheduled notifications:

```yaml
# In pubspec.yaml
dependencies:
  flutter_local_notifications: ^17.2.2
  timezone: ^0.9.4
```

### Initialize Timezone
```dart
import 'package:timezone/data/latest.dart' as tz;
import 'package:timezone/timezone.dart' as tz;

void main() {
  tz.initializeTimeZones();
  runApp(MyApp());
}
```

### Why Timezone is Important
- **Scheduled notifications** rely on timezone data
- **Daylight saving time** adjustments
- **Cross-timezone** app usage
- **Accurate timing** for recurring notifications

## Runtime Permission Handling (Android 13+)

```dart
// Request notification permission
final AndroidFlutterLocalNotificationsPlugin? androidImplementation =
    flutterLocalNotificationsPlugin.resolvePlatformSpecificImplementation<
        AndroidFlutterLocalNotificationsPlugin>();

final bool? granted = await androidImplementation?.requestNotificationsPermission();
```

## Key Notes
- Android 13+ requires explicit notification permission request
- Exact alarm permissions needed for precise scheduling
- Timezone setup is mandatory for scheduled notifications
- Boot completed permission allows notifications after device restart

## Scheduling Formats & Examples

### Daily Notifications
```dart
// Schedule daily at 9:00 AM
await flutterLocalNotificationsPlugin.zonedSchedule(
  0,
  'Daily Reminder',
  'Your daily notification',
  tz.TZDateTime.now(tz.local).add(Duration(seconds: 5)),
  const NotificationDetails(
    android: AndroidNotificationDetails('daily_channel', 'Daily Notifications'),
  ),
  androidAllowWhileIdle: true,
  uiLocalNotificationDateInterpretation: UILocalNotificationDateInterpretation.absoluteTime,
  matchDateTimeComponents: DateTimeComponents.time, // Daily repeat
);

// Format: 2024-03-15 09:00:00.000
// Next: 2024-03-16 09:00:00.000 (same time daily)
```

### Weekly Notifications
```dart
// Schedule weekly on Monday at 10:00 AM
await flutterLocalNotificationsPlugin.zonedSchedule(
  1,
  'Weekly Reminder',
  'Your weekly notification',
  _nextInstanceOfMonday(),
  const NotificationDetails(
    android: AndroidNotificationDetails('weekly_channel', 'Weekly Notifications'),
  ),
  androidAllowWhileIdle: true,
  uiLocalNotificationDateInterpretation: UILocalNotificationDateInterpretation.absoluteTime,
  matchDateTimeComponents: DateTimeComponents.dayOfWeekAndTime, // Weekly repeat
);

// Format: 2024-03-18 10:00:00.000 (Monday)
// Next: 2024-03-25 10:00:00.000 (Next Monday)
```

### One-Time Schedule
```dart
// Schedule once at specific date-time
await flutterLocalNotificationsPlugin.zonedSchedule(
  2,
  'One-time Reminder',
  'Your scheduled notification',
  tz.TZDateTime(tz.local, 2024, 7, 15, 14, 30), // July 15, 2024 at 2:30 PM
  const NotificationDetails(
    android: AndroidNotificationDetails('once_channel', 'One-time Notifications'),
  ),
  androidAllowWhileIdle: true,
  uiLocalNotificationDateInterpretation: UILocalNotificationDateInterpretation.absoluteTime,
  payload: payload != null ? jsonEncode(payload) : null, // Important for data passing
);

// Format: 2024-07-15 14:30:00.000
// Will trigger only once on this exact date-time
```

### Payload Usage Example
```dart
// With payload data
Map<String, dynamic> notificationData = {
  'type': 'reminder',
  'userId': '123',
  'action': 'open_screen'
};

await _notificationsPlugin.zonedSchedule(
  id,
  title,
  body,
  scheduledDate,
  const NotificationDetails(android: androidDetails, iOS: iosDetails),
  androidScheduleMode: AndroidScheduleMode.exactAllowWhileIdle,
  payload: jsonEncode(notificationData), // Convert to JSON string
);
```

### Payload Important Notes
- **Payload is NOT required** for notification to trigger
- **Notification will fire** even with `payload: null`
- **Payload is only needed** when you want to pass data
- **Use payload when** you need to handle notification tap actions
- **Without payload** = notification shows but no data passed to onTap handler

```dart
// Works fine - notification will trigger
await flutterLocalNotificationsPlugin.zonedSchedule(
  1,
  'Simple Notification',
  'This will trigger without payload',
  scheduledDate,
  notificationDetails,
  // No payload parameter - notification still works
);
```

### AndroidScheduleMode Explained

**`AndroidScheduleMode.exactAllowWhileIdle`** means:
- **Exact timing**: Notification fires at exact scheduled time
- **Allow while idle**: Works even when device is in Doze mode/App Standby
- **Battery optimization bypass**: Ignores power saving restrictions
- **Precise delivery**: Most reliable for time-critical notifications

```dart
// Different schedule modes:
androidScheduleMode: AndroidScheduleMode.exact,              // Exact time but may be delayed in Doze mode
androidScheduleMode: AndroidScheduleMode.exactAllowWhileIdle, // Exact time + works in Doze mode
androidScheduleMode: AndroidScheduleMode.inexact,            // Approximate time (battery friendly)
```

**When to use `exactAllowWhileIdle`:**
- ✅ Medication reminders
- ✅ Important appointments
- ✅ Time-critical alerts
- ❌ Simple app notifications (use `inexact` for better battery)

### Battery Optimization & Permission Comparison

**Best for Battery & Permissions:**
```dart
androidScheduleMode: AndroidScheduleMode.inexact, // RECOMMENDED for most cases
```

**Comparison Table:**
| Mode | Battery Impact | Permission Issues | Reliability | App State Required |
|------|---------------|-------------------|-------------|-------------------|
| `inexact` | ✅ Best | ✅ No issues | ⚠️ May delay 5-15min | ❌ Works in background |
| `exact` | ⚠️ Medium | ⚠️ May be restricted | ✅ Exact timing | ❌ Works in background |
| `exactAllowWhileIdle` | ❌ Worst | ❌ High restriction risk | ✅ Always exact | ❌ Works in background |

### App State Behavior

**All modes work in ALL app states:**
- ✅ **App closed/killed** - Notifications will trigger
- ✅ **App in background** - Notifications will trigger  
- ✅ **App in foreground** - Notifications will trigger
- ✅ **Device locked** - Notifications will trigger

```dart
// RECOMMENDED setup for most apps:
await flutterLocalNotificationsPlugin.zonedSchedule(
  id,
  title,
  body,
  scheduledDate,
  notificationDetails,
  androidScheduleMode: AndroidScheduleMode.inexact, // Better battery, fewer permission issues
  uiLocalNotificationDateInterpretation: UILocalNotificationDateInterpretation.absoluteTime,
);
```

**Use `exactAllowWhileIdle` only when:**
- Exact timing is critical (medicine, appointments)
- You've handled battery optimization permissions properly

### UILocalNotificationDateInterpretation Explained

**`UILocalNotificationDateInterpretation.absoluteTime`** means:
- **Absolute time**: Use the exact date-time you specify
- **No system adjustment**: System won't modify your scheduled time
- **Cross-platform consistency**: Same behavior on iOS and Android
- **Recommended for most cases**: Most predictable behavior

```dart
// Different interpretation modes:
uiLocalNotificationDateInterpretation: UILocalNotificationDateInterpretation.absoluteTime,  // Use exact time (RECOMMENDED)
uiLocalNotificationDateInterpretation: UILocalNotificationDateInterpretation.wallClockTime, // System may adjust time
```

**Comparison:**
| Mode | Behavior | When to Use |
|------|----------|-------------|
| `absoluteTime` | ✅ Exact time as specified | ✅ Most cases (recommended) |
| `wallClockTime` | ⚠️ System may adjust time | ❌ Rarely needed |

**Example:**
```dart
// You schedule for: 2024-07-15 14:30:00
// absoluteTime = fires exactly at 2024-07-15 14:30:00
// wallClockTime = system might adjust to 2024-07-15 14:35:00 (if busy)
```

