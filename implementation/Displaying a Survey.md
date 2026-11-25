There are two ways to display a survey:

* Web Survey - present a webview using an online/web Forsta Plus survey
* Native - present custom rendered questions within your app

Note that you can display both web and native surveys within your app.  Often it is easiest to get started by using a web survey and then transition to use native rendering.

### Web Survey

Displaying a web survey is very easy!

Here is an example scenario script to trigger a web survey:

```javascript
var ctx = sdk();

ctx.events.on("onFeedbackButton", function(data) {
    ctx.startWebSurvey("p123456789", {});
});
```

Then in your app code:

##### Android

```kotlin
class MyMainFragment : Fragment(), ProgramCallback {

    // My app fragment implementation ...

    // ProgramCallback implementation starts

    override fun onWebSurveyStart(fragment: SurveyWebViewFragment) {
        val activity = this.requireActivity()
        fragment.setCallback(MySurveyCallback())
        fragment.show(activity.supportFragmentManager, "SurveyWebViewFragment")
    }
}
```

##### iOS

```swift
class MyMainController: UIViewController, ProgramCallback {
  // My app controller implementation ...

  // ProgramCallback implementation starts

  func onWebSurveyStart(surveyWebView: SurveyWebViewController) {
    surveyWebView.delegate = self
    present(surveyWebView, animated: true)
  }
}
``` 

#### Access the survey URL directly

This provides a way to integrate `ProgramCallback` for an existing WebView implementation.

```kotlin
// Android
override fun onWebSurveyStart(fragment: SurveyWebViewFragment) {
    // getSurveyUrlAsync() is long running process
    // If you are using getSurveyUrl() method, please make sure run on background thread 
    GlobalScope.launch {
        val surveyUrl = surveyWebView.getSurveyUrlAsync().await()
        withContext(Dispatchers.Main) {
            val authorization = surveyUrl.token
            myWebView.loadUrl(surveyUrl.url, mapOf("Authorization" to authorization))
        }
    }
}
```

```swift
// iOS
func onWebSurveyStart(surveyWebView: SurveyWebViewController) {
    surveyWebView.getSurveyUrl { surveyUrl, _ in
        if let urlRequest = surveyUrl?.urlRequest {
            DispatchQueue.main.async {
                myWebView.load(urlRequest)
            }
        }
    }
}
``` 

#### Detecting survey completion

This provides a way to detect survey completion for an existing WebView implementation.

```kotlin
// Android
// SDK provides extension method
yourWebView.enableSurveyAutoDismiss {
    // implement your on close logic
}
```

```swift
// iOS
let config = WKWebViewConfiguration()
let contentController = WKUserContentController()
contentController.enableSurveyAutoDismiss(callback: self)
config.userContentController = contentController
yourWebView = WKWebView(frame: .zero, configuration: config)

// Implement protocol
extension YourController: SurveyWebViewCallback {
  public func onSurveyClosed() {
    // implement your on close logic
  }
}
```

#### Detecting survey completion / cancelation within Digital Feedback Program script

_Available: 4.0.3+_

If your app uses the built-in `SurveyWebViewFragment` / `SurveyWebViewController`, the SDK automatically
sends the following events to your program script:

- `EventName.onWebViewSurveyCompleted`
- `EventName.onWebViewSurveyCanceled`

If your app uses a custom WebView, you must send these events yourself as shown below.

##### Access survey information

Sending either event requires the survey's `serverId`, `programKey` and `projectId`. These are available on
the fragment / controller handed to you in `onWebSurveyStart`, so capture them there.

```kotlin
// Android
override fun onWebSurveyStart(fragment: SurveyWebViewFragment) {
    val serverId = fragment.serverId
    val programKey = fragment.programKey
    val projectId = fragment.projectId
}
```

```swift
// iOS
func onWebSurveyStart(surveyWebView: SurveyWebViewController) {
    // Keep a reference to the controller, or just to these three values
    self.serverId = surveyWebView.serverId
    self.programKey = surveyWebView.programKey
    self.projectId = surveyWebView.projectId
}
```

##### Completion event

Send this notification from the code that runs when a survey is completed.

```kotlin
// Android
override fun onWebSurveyStart(fragment: SurveyWebViewFragment) {
    yourWebView.enableSurveyAutoDismiss {
        // implement your on close logic
        TriggerSDK.notifyEvent(
            fragment.serverId,
            fragment.programKey,
            "__onWebViewSurveyCompleted",
            mutableMapOf("projectId" to fragment.projectId)
        )
    }
}
```

```swift
// iOS
extension YourService: SurveyWebViewCallback {
    func onSurveyClosed() {
        // implement your on close logic
        TriggerSDK.notifyEvent(
            serverId: serverId,
            programKey: programKey,
            event: "__onWebViewSurveyCompleted",
            data: ["projectId": projectId]
        )
    }
}
```

##### Cancelation event

Send this notification from the code that runs when a survey is dismissed without being completed, for
example your close button or back press handler.

```kotlin
// Android
TriggerSDK.notifyEvent(
    serverId,
    programKey,
    "__onWebViewSurveyCanceled",
    mutableMapOf("projectId" to projectId)
)
```

```swift
// iOS
TriggerSDK.notifyEvent(
    serverId: serverId,
    programKey: programKey,
    event: "__onWebViewSurveyCanceled",
    data: ["projectId": projectId]
)
```


### Native Rendered Survey

The SDK provides a survey engine and full APIs to display surveys natively within your app allowing for a tightly integrated in-app experience.
 
[Native UI Survey Integration](native-ui-survey-integration)
