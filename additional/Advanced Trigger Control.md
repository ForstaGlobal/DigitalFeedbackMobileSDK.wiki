The SDK provides advanced management for triggering.

* [Data Exchange With a Program](#data-exchange-with-a-program)
    * [Pass Data To a Program](#pass-data-to-a-program)
    * [Receive Data From a Program](#receive-data-from-a-program)
    * [Pre-load Program Variables](#pre-load-program-variables)
* [Access / Delete Program Entry](#access--delete-program-entry)


## Data Exchange With Program

The SDK provides multiple solutions to exchange data between the app and program scenarios.

### Pass Data To a Program

To pass data to a program, you can add parameter to the notify event.

##### Android

```kotlin
// Notify your event with custom data
val customData = mapOf<String, String?>("myData" to "This is my data")
TriggerSDK.notifyEvent("<Application Event Name>", customData)
```

##### iOS

```swift
// Notify your event with custom data
let customData = ["myData": "This is my data"]
TriggerSDK.notifyEvent(event: "<Application Event Name>", data: customData)
```

Data passed is available from the `data` parameter in the scenario event registration function.

```javascript
// Trigger Program Scripting
ctx.events.on("<App Event>", function(data) {
    let passedData = data.myData
});
```

### Receive Data From a Program

It is also possible to pass data from a program when calling action functions:

* `ctx.startSurvey("<Survey ID>", { myData: "This is my data" })`
* `ctx.appFeedback({ myData: "This is my data" })`

Data is available from `data` parameter in `ProgramCallback` functions.

##### Android

```kotlin
class MyProgramCallback: ProgramCallback {
    ...

    override fun onSurveyStart(config: SurveyFrameConfig) {
        ... // Handle config

        val passed = config.customData["myData"]
        // passed == This is my data

        ... // Further config handling
    }

    override fun onAppFeedback(triggerInfo: TriggerInfo, data: Map<String, String?>) {
        val passed = data["myData"]
        // passed == This is my data
    }
}
```

##### iOS

```swift
class MyProgramCallback: ProgramCallback {
    ... 
    
    func onSurveyStart(config: SurveyFrameConfig) {
        ... // Handle config
            
        let passed = config.customData["myData"]
        // passed == This is my data

        ... // Further config handling 
    }

    func onAppFeedback(triggerInfo: TriggerInfo, data: [String: String?]) {
        let passed = data["myData"]
        // passed == This is my data
    }
}
```

### Pre-load Program Variables

The SDK provides full access to program variables. These variables are stored in local database and are not removed even when a program is removed.

##### Android

```kotlin
val myVariableKey = "myVariable"
val myVariableValue = "myValue"
// Set
TriggerSDK.setProgramVariable(serverId, programKey, myVariableKey, myVariableValue)

// Remove value
TriggerSDK.setProgramVariable(serverId, programKey, myVariableKey, null)

// Get
val retrievedValue = TriggerSDK.getProgramVariable(serverId, programKey, myVariableKey)
```

##### iOS

```swift
let myVariableKey = "myVariable"
let myVariableValue = "myValue"
// Set
try! TriggerSDK.setProgramVariable(serverId: serverId, programKey: programKey, key: myVariableKey, value: myVariableValue)

// Remove value
try! TriggerSDK.setProgramVariable(serverId: serverId, programKey: programKey, key: myVariableKey, value: nil)

// Get
let retrievedValue = try! TriggerSDK.getProgramVariable(serverId: serverId, programKey: programKey, key: myVariableKey)
```


## Access / Delete Program Entry

The SDK provides functions to retrieve downloaded programs and remove a specific program if required.

> When a program is removed, event listening will be stopped for that program.

##### Android

```kotlin
val serverId = ConfirmitServer.UK.serverId
// Get Program List 
val programList = TriggerSDK.getPrograms(serverId)

// Remove Program
val programKey = "<Program Key>"
TriggerSDK.deleteProgram(serverId, programKey)
```

##### iOS

```swift
let serverId = ConfirmitServer.uk.serverId
// Get Program List
let programList = try! TriggerSDK.getPrograms(serverId: serverId)

// Remove Program
let programKey = "<Program Key>"
try! TriggerSDK.deleteProgram(serverId: serverId, programKey: programKey)
```
