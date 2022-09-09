`TriggerSDK` provides integration with `ProgramCallback`:

##### Android

```kotlin
val serverId = ConfirmitServer.UK.serverId
val programKey = "<Program Key>"
val programCallback: ProgramCallback = ...
TriggerSDK.setCallback(serverId, programKey, programCallback)
```

##### iOS

```swift
let serverId = ConfirmitServer.uk.serverId
let programKey = "<Program Key>"
let programCallback: ProgramCallback = ...
TriggerSDK.setCallback(serverId: serverId, programKey: programKey, callback: programCallback)
```

<br/>

In this listener, you are able to be notified of the following app lifecycle events:

##### When scenario is loaded / started (`onScenarioLoad`)

At this stage, the SDK will run scenario scripts the first time and start listening to events from the app.  It will also provide errors if the scenario script contains scripting errors during first run.

##### When scenario script contains an error (`onScenarioError`)

If error occurs during processing of a scenario script, this function will be called with error details.

##### When survey download is completed (`onSurveyDownloadCompleted`)

When scenario script triggers `ctx.downloadSurvey()`, the SDK will automatically start downloading the survey.  After survey download is completed, this function will be called with details.

If the survey fails to download, this function will provide error details.

##### When web survey start is requested (`onWebSurveyStart`)

When a scenario script triggers `ctx.startWebSurvey()`, this function will be called, and provide `SurveyFrameConfig`.

`SurveyWebViewFragment` (iOS: `SurveyWebViewController` ) contains full information about web survey. The app can simply uses it to show web survey in dialog.

##### When native survey start is requested (`onSurveyStart`)

When a scenario script triggers `ctx.startSurvey()`, this function will be called, and provide `SurveyFrameConfig`.

`SurveyFrameConfig` contains full information about survey, and will be used by native survey integration. The app can simply pass to `SurveyFrame` in order to start a new survey, or manually retrieve values from the survey.

##### When app feedback is requested (`onAppFeedback`)

When a scenario script triggers `ctx.appFeedback()`, this function will be called.

This function is designed to be used when program needs to trigger custom app events, such as prompting for an app store review dialog or any other custom app action.

For a more advanced implementation, read [Advanced Trigger Control](advanced-trigger-control)
