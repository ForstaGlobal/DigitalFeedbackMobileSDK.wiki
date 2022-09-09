Survey triggering is determined by the Digital Feedback scenario script defined for your program and can be modified at any time on the web console.

Surveys can then be presented using either: 

an online web survey using a webview

```javascript
var ctx = sdk();

ctx.events.on("onFeedbackButton", function(data) {
    ctx.startWebSurvey("p123456789", {});
});
```

or, using a native rendered survey

```javascript
// Example scenario to start a native survey
var ctx = sdk().downloadSurvey("p123456789");

ctx.events.on("onFeedbackButton", function(data) {
    ctx.startSurvey("p123456789", {});
});
```

