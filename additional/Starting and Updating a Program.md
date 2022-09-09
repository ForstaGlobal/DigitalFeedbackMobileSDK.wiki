When a program is downloaded successfully, the SDK will automatically run the enabled scenario scripts, and start listening for app events.

If an update is made to existing program (e.g. a new version is published), once a download has been triggered, the SDK will stop the current running program and start the new downloaded program automatically.  This process is optimized such that if there are no changes detected in the newer program, the SDK will continue running the current program without interruption.

### Survey Completion Counters
Completion counters are completed respondents count for a scenario.  Counters are global in scope and include all app users.  Counters are used by scenario scripting for advanced trigger logic.

Completion counters are updated any time a program is downloaded.

The program download is optimized and will only download the program again if changes are detected between the app and server content.  If no changes are detected, only the program scenario completion counters are updated.  The payload for this is typically very small, e.g.

```javascript
{ scenario1: 30, scenario2: 50 }
```

So because of this optimization, it should generally not be a concern to make this request as frequently as you feel it is necessary to check for program updates and scenario completion counters.

### Testing an Unpublished Program
Normally the SDK only downloads published (e.g. live) programs by default.

If you need to make changes to an existing live program, it is often necessary to test the changes before publishing to ensure they are correctly configured.  To enable testing of unpublished program versions, enable test mode before downloading:

```swift
TriggerSDK.testMode = true
```

Depending on your app setup, you may already have a way to put your app into test mode such as with a reserved user account or special/hidden steps.
