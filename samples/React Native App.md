## React-Native

### Initialization the SDK

For Android you will need additional setup and pass a reference of the application to MobileSdkModule, this can be done in your MainApplication class.

#### Kotlin
```kotlin
import com.mobilesdk.MobileSdkModule;

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        MobileSdkModule.application = this;
    }
}   
```

#### Javascript
```javascript
import * as MobileSdk from '@forstaglobal/react-native-mobilesdk';

MobileSdk.initSdk();

MobileSdk.configureUk(<ClientId>, <ClientSecret>);
```

#### Setup callback
```javascript
export default class TriggerListener implements ISdkListener {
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
}

// Register the callback class to 
import { TriggerManager } from '@forstaglobal/react-native-mobilesdk';

TriggerManager.setSdkListener(new TriggerListener());
```

#### Survey Webview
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

