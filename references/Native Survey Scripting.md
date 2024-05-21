When using the SDK to present native rendered surveys, the following scripting functions are supported:

```javascript
GetStatus()
f()
GetSurveyChannel()
GetRespondentValue()
SetRespondentValue()
```
> For more information on using these functions, please refer to the Forsta Plus Scripting Manual.


### SDK Information

```javascript
GetSDKInfo(): {
    HostAppVersion: string
    SDKVersion: string
}
```

### Device Information

```javascript
GetSDKDeviceInfo(): {
    OS: string          // - OS version
    UniqueID: string    // - Value provided from UniqueID provider in app
    Platform: string    // - iOS | Android
    Model: string
}
```

### QueryString / Custom Data

```javascript
GetCustomData(key: string): string

// Available: 3.12.0+
Request.QueryString: string
Request.QueryString.item(key: string): string
```

### Triggering 

```javascript
// - SDK only supports primitive types for values in JSObject 
TriggerSDK.notifyEvent(eventName: string, data: JSObject = {})
TriggerSDK.notifyAppFeedback(eventName: string, data: JSObject = {})
```
