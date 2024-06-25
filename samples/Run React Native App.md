This SDK package includes a sample app that demonstrates all core features and provides a good starting point especially if you choose to [render surveys using native interface](native-ui-survey-integration)

### Android / Kotlin

For Android you will need additional setup and pass a reference of the application to MobileSdkModule, this can be done in your MainApplication class.

```kotlin
import com.mobilesdk.MobileSdkModule;

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        MobileSdkModule.application = this;
    }
}   
```

### React Native

```javascript
import * as MobileSdk from '@forstaglobal/react-native-mobilesdk';

ConfirmitSdk.initSdk();

ServerSdk.configureUk(<ClientId>, <ClientSecret>);
```
 
### Setup callback

```javascript
onSurveyWebview(model: IWebSurveyModel) {
  // When a survey webview triggers it lets the user know the url and token value which allows the user to open their webview survey
  const token = model.token;
  const url = model.url;
}

onScenarioLoad(model: IScenarioCallback) {
  // when loading scenario successful
}

onScenarioError(model: IScenarioCallback) {
  // error when loading scenario
}

onSurveyStart = (events: ISurveyModel) => {
  // When a survey was requested to start
};


// Register the callback class to 
import { TriggerManager } from '@forstaglobal/react-native-mobilesdk';

TriggerManager.setOnWebSurveyStart(this._onWebSurvey);
TriggerManager.setOnScenarioLoad(this._onScenarioLoad);
TriggerManager.setOnScenarioError(this.onScenarioError);
TriggerManager.setOnSurveyStart(this._onSurveyStart);
```

### Survey Webview

```javascript
private onSurveyClosed = () => {
    // Survey has finished, perform your action
}

render() {
    <SurveyWebView
        onSurveyClosed={this.onSurveyClosed}
        source={{
            uri: url,
            headers: {
                'authorization': token
            }
        }}
    />
}
```
