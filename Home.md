## Quick Sample

The following is a sample implementation showing all code required to trigger a survey when a feedback button is tapped in your app.

#### Digital Feedback program 

Digital Feedback scenarios are modified directly on the Forsta Plus web application at any time, no app code changes are required to change triggering rules or target survey.

```javascript
var ctx = sdk();
ctx.events.on("onFeedbackButton", function(data) {
    ctx.startWebSurvey("p123456789", {});
});
```
 
### App Implementation 

> NOTE: The SDK must first be initialized, see [Initializing the SDK](initializing-the-sdk)

#### React-Native

For React Native implementation, please check [Run React Native App](run-react-native-app)

#### Android

Define which server you are using and Digital Feedback program to use:

```kotlin
val serverId = ConfirmitServer.UK.serverId
val programKey = "g7dB6P"
// your program key will be different from above, only shown for demo purposes
```

Download the program:

```kotlin
val result = TriggerSDK.downloadAsync(serverId, programKey).await()
```

Using a feedback button within your app, send the app event to the SDK:

```kotlin
fun onButtonClick() {
    TriggerSDK.notifyEvent(serverId, programKey, "onFeedbackButton")
}
```

Implement the callback to display a survey using an embedded webview

```kotlin
class MyMainFragment : Fragment(), ProgramCallback {

    override fun onWebSurveyStart(fragment: SurveyWebViewFragment) {
        val activity = this.requireActivity()
        fragment.show(activity.supportFragmentManager, "SurveyWebViewFragment")
    }

    // + other required callback events
}
```

#### iOS

Define which server you are using and Digital Feedback program to use:

```swift
let serverId = ConfirmitServer.uk.serverId
let programKey = "g7dB6P"
// your program key will be different from above, only shown for demo purposes
```

Download the program:

```swift
TriggerSDK.download(serverId: serverId, programKey: programKey)  { _, _ in }
```

Using a feedback button within your app, send the app event to the SDK:

```swift
@IBAction func onButtonClicked(_ sender: Any) {
  TriggerSDK.notifyEvent(serverId: serverId, programKey: programKey, event: "onFeedbackButton", data: [:])
}
```

Implement the callback to display a survey using an embedded webview

```swift
class MyMainController: UIViewController, ProgramCallback {
  func onWebSurveyStart(surveyWebView: SurveyWebViewController) {
    surveyWebView.delegate = self
    present(surveyWebView, animated: true)
  }

    // + other required callback events
}
```

[Extended samples](sample) showing all available events.

> Want to show in-app native rendered surveys? <br/> See [Native UI Survey Integration](native-ui-survey-integration)
