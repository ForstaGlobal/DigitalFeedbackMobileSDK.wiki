Notify the SDK when events occur in your app.  These events can then be used within a Digital Feedback program to trigger a survey.

### Android

```kotlin
// Notify your event
TriggerSDK.notifyEvent("<Application Event Name>")

// Notify your event with custom data
val customData = mapOf<String, String?>("<Data Key>" to "<Data Value>")
TriggerSDK.notifyEvent("<Application Event Name>", customData)
```

### iOS

```swift
// Notify your event
TriggerSDK.notifyEvent(event: "<Application Event Name>")

// Notify your event with custom data
let customData = ["<Data Key>": "<Data Value>"]
TriggerSDK.notifyEvent(event: "<Application Event Name>", data: customData)
```


### Built-in Events
The SDK also has built-in reserved events.

#### Application Foreground

```swift
// Notify reserved app event: EventName.AppForeground
TriggerSDK.notifyAppForeground()
```

> Recommend calling `notifyAppForeground` when the app goes to the foreground in order to use the "AppForeground" within a scenario script.

#### App Feedback

This is generic event that can be used for any purpose you like.  It is not related to any specific in-app event.

```swift
// Notify reserved app event: EventName.AppFeedback
TriggerSDK.notifyAppFeedback()
```

#### Beacon Triggering

> NOTE: The SDK does not perform any beacon monitoring or triggering on behalf of your app.  

If your app is configured to listen for beacon events, consider using the following events to allow your Digital Feedback scenario scripts to perform actions based on these events.

* BeaconEnter - this event occurs when the device enters the beacon broadcast range.  
* BeaconExit - occurs when the device leaves the beacon broadcast range.

```swift
val info = TriggerBeaconInfo("UUID", majorNumber, minorNumber)

// Notify reserved app event: EventName.BeaconEnter
TriggerSDK.notifyBeaconEnter(info)

// Notify reserved app event: EventName.BeaconExit
TriggerSDK.notifyBeaconExit(info)
```