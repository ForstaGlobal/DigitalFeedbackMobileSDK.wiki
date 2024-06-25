The SDK provides APIs to build surveys displayed using the native UI.

* [Create Survey Frame](#create-survey-frame)
* [Survey Flow / Navigation Control](#survey-flow--navigation-control)
* [Integrate with Survey Lifecycle](#integrate-with-survey-lifecycle)
* [Survey Page / Question UI Integration](#survey-page--question-ui-integration)
* [Configuring Survey Frame](#configuring-survey-frame)
* [Access / Modify Survey Entry](#access--modify-survey-entry)
* [Load / Start Survey Without Trigger](#load--start-survey-without-trigger)
* [Unique ID Provider](#unique-id-provider)


## Create Survey Frame

Survey Frame is the core interface object that manages:

* Survey Setup
* Survey Presentation
* Survey Navigation / Close

To create a Survey Frame, simply instantiate the `SurveyFrame` class.

`SurveyFrame` represents each attempt of survey response, so a new `SurveyFrame` must be instantiated each time a new survey needs to be presented.

#### Android

> Recommend using `onCreate` on activity or fragment, where `SurveyFrame` can interact with the UI.

```kotlin
class MySurveyFragment : Fragment() {

    private lateinit var surveyFrame: SurveyFrame

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Initialize Survey Frame
        surveyFrame = SurveyFrame()
    }
}
```

#### iOS

> Recommended place will be `viewDidLoad` on `ViewController`, where `SurveyFrame` can interact with UI.

```swift
class ViewController: UIViewController {
    private var surveyFrame: SurveyFrame!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        // Initialize Survey Frame
        surveyFrame = SurveyFrame()
    }
}
```

#### React-Native

SurveyFrame is created as part of the wrapper SurveySdk.startSurvey(serverId, programKey, surveyId). Call this on surveyStart callback.


## Survey Flow / Navigation Control 

`SurveyFrame` provides functions to control and navigate survey flow.

* `start()`
    * Will trigger the initial survey start. Only needs to be called once.
* `next()`
    * Will navigate to the next page in the survey.
    * If survey answers contain validation errors, navigation will stay on same page with errors.
* `back()`
    * Will navigate to the previous page in the survey.
* `quit(upload: Boolean)`
    * Will stop the survey immediately. If `upload` flag is true, the SDK will upload the incomplete response.

#### React-Native
`PageControl` provides the same functions to control and navigate the survey flow.


## Integrate with Survey Lifecycle

#### Android

`SurveyFrame` provides integration with `SurveyFrameLifecycleListener`:

```kotlin
surveyFrame.surveyFrameLifeCycleListener = ...
```

#### iOS
`SurveyFrame` provides integration with `SurveyFrameDelegate`:

```swift
surveyFrame.delegate = ...
```

<br/>

In this listener, you are able to be notified on four events:

##### When survey page(questions) are ready to present (`onSurveyPageReady`)

At this stage, you mostly want to construct UI elements, based on the passed question models. `SurveyPage` contains full models that are required to display and interact with the survey.

##### When survey is finished (`onSurveyFinished`)

When the user has completed all question in the survey, this event will be triggered. You can then perform any post-survey actions such as navigating back to the app primary display.

##### When survey is canceled (`onSurveyQuit`)

This event is only triggered by `SurveyFrame.quit()` method. Use this when you would like to allow the user to opt-out (cancel) the current survey.  

##### When survey contains an error (`onSurveyErrored`)

This event is triggered when a survey contains a design error. For example, if the survey definition contains a scripting error that the SDK is unable to process, the survey will be stopped, and this event will be triggered.  In general practice, this should only occur during survey design and testing.



## Survey Page / Question UI Integration

The SDK provides full model structure to render your own UI design through `onSurveyPageReady`.
Also, each model provides functions to update answer and perform input validation.

### Survey Page / Navigation Control

`SurveyPage` is the root model that represents the current survey page displayed. It also provides flags whether to display "Next" and "Back" buttons.

```kotlin
// Android Example
// Get current page title
val pageTitle = surveyPage.title.get()

// Get visibilities for navigation buttons
surveyPage.showBackward
surveyPage.showForward

// Get questions
val questions: List<Question> = surveyPage.questions
```


### Accessing Question Object

`SurveyPage` provides question models through the `Question` interface.

Cast the `Question` interface object to each question type object to provide access to all possible methods.

> Cast the object based on the `QuestionType` or using type check.

```kotlin
// Android Example
val questions = surveyPage.questions
// Loop through question in current survey page, and generate Views
for (question in questions) {
    when(question.nodeType) {
        QuestionType.TEXT -> { // If question type is TEXT
            // Build Text question UI component
        }
        QuestionType.INFO -> { // If question type is INFO
            // Build Info question UI component
        }
    }
    // ... More question type integrations

    // OR using type check
    if (question is TextQuestion) {
        // Build Text question UI component
    }
}
```

#### Question type map:

| Survey Item | QuestionType | Class |
| --- | --- | --- |
| Informational text | INFO | InfoQuestion |
| Text | TEXT | TextQuestion |
| Numeric | NUMERIC | NumericQuestion |
| Single choice | SINGLE | SingleQuestion |
| Multi choice | MULTI | MultiQuestion |
| Others | NOT_SUPPORTED | NotSupportedQuestion |


## Configuring Survey Frame

When `SurveyFrame` loads a survey, it accepts `SurveyFrameConfig` object which provides options for a survey.


### Set Survey Language

To set the survey language, pass the language ID.

```kotlin
// Android Example
val config: SurveyFrameConfig ...
val surveyLanguageId = 8 // example
config.languageId = surveyLanguageId
```

Language IDs are defined within the Forsta Plus environment.  Language IDs are then mapped to ISO 639 language codes. You can use `Survey` object to access language information.

```kotlin
// Android Example
val survey = SurveySDK.getSurvey("<Server ID>", "<Survey ID - p000000>")

// Default language
val defaultLanguage = survey!!.getDefaultLanguage()

// List of supported languages
val supportedLanguages = survey.languages

// Find language ID from ISO 639 code
val myCode = "en-us"
for (language in supportedLanguages) {
    if (myCode == language.code) {
        // Found!
        val myId = language.id
    }
}
```

### Pre-load Respondent Values

To pre-load Respondent Values, pass a collection of "Field" - "Value" pairs.

> Pre-loaded values are available from survey scripting using `GetRespondentValue()` function.

```kotlin
// Android Example
val config: SurveyFrameConfig ...

val valueMap = mutableMapOf<String, String>()
valueMap["email"] = "john.smith@example.com"
valueMap["name"] = "John Smith"

config.respondentValues = valueMap
```

### Pass Custom Data

Custom Data can be passed from the Digital Feedback scenario and accessed within the survey using the `Request.QueryString.item()` scripting function. Unlike respondent values, these values will not be saved to the respondent database.

```kotlin
// Android Example
val config: SurveyFrameConfig = ...
// Set
config.customData["<Value Key>"] = "<Value>"
// Access
val currentValue = config.customData["<Value Key>"]
```

### Passing Custom Data and Respondent Values in React-Native
```javascript
SurveySdk.startSurvey(serverId, programKey, surveyId, { customDataKey: 'customData' }, {respondentValueKey: 'respondentValue'});
```

## Access / Modify Survey Entry

After the survey is downloaded, you can access and modify the downloaded survey. 
All methods are available from `SurveySDK` instance.

```kotlin
// Android Example
val serverId = "<Server ID>"
val surveyId = "<Survey ID>"
// Get specific survey
val survey = SurveySDK.getSurvey(serverId, surveyId)
// Delete specific survey
SurveySDK.deleteSurvey(serverId, surveyId)
// Get all downloaded surveys
val surveys = SurveySDK.getSurveyList()
```


When the survey is ready, simply construct `SurveyFrameConfig` with the Forsta Plus Server ID and Survey ID:

```kotlin
// Android Example
// - Your survey / project ID
val surveyId = "<Survey ID - p00000000>"
surveyFrame.load(SurveyFrameConfig(serverId, surveyId))
surveyFrame.start()
```


## Unique ID provider

The SDK allows passing custom identifiers to the survey using in-survey JavaScript scripting:
```javascript
// From survey scripting
GetSDKDeviceInfo().UniqueID
```

To utilize this function, you need to register `UniqueIdProvider` implementation.

#### Android

```kotlin
// Implementation
class MyUniqueIdProvider : UniqueIdProvider {
    
    override fun getUniqueId(): String {
        // NOTE: Can return different value based on your implementation
        return "<own identifier>"
    }
}

// Register
SurveySDK.setUniqueIdProvider(MyUniqueIdProvider())
```

#### iOS

```swift
// Implementation
class MyUniqueIdProvider: UniqueIdProvider {
    func getUniqueId() -> String {
        // NOTE: Can return different value based on your implementation
        return "<own identifier>"
    }
}

// Register
SurveySDK.setUniqueIdProvider(provider: MyUniqueIdProvider())
```
