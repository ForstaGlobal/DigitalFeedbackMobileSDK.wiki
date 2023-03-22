Notify the SDK with Journey Logs for reporting and analytics. Completed journeys are allowed to be uploaded to Hub's CustomData Tables.

### Android

```kotlin
// Add journey event
val customData = mapOf<String, String?>("eventName" to "eventName", "<Data Key>" to "<Data Value>")
TriggerSDK.addJourneyLog(customData)
```

### iOS

```swift
// Notify journey event
let customData = ["eventName": "<Name of Event>", "<Data Key>": "<Data Value>"]
TriggerSDK.addJourneyLog(data: customData)
```