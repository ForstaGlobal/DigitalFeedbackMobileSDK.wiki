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

### Native Rendered Survey

The SDK provides a survey engine and full APIs to display surveys natively within your app allowing for a tightly integrated in-app experience.
 
[Native UI Survey Integration](native-ui-survey-integration)
