The SDK provides APIs to build surveys displayed using the native UI.

* [Quick Sample](#quick-sample)
* [Create Survey Frame](#create-survey-frame)
* [Survey Flow / Navigation Control](#survey-flow--navigation-control)
* [Integrate with Survey Lifecycle](#integrate-with-survey-lifecycle)
* [Survey Page / Question UI Integration](#survey-page--question-ui-integration)
* [Configuring Survey Frame](#configuring-survey-frame)
* [Access / Modify Survey Entry](#access--modify-survey-entry)
* [Load / Start Survey Without Trigger](#load--start-survey-without-trigger)
* [Unique ID Provider](#unique-id-provider)



## Quick Sample

#### Android

```kotlin
class MySurveyFragment : Fragment(), SurveyFrameLifecycleListener, ProgramCallback, View.OnClickListener {

    private lateinit var surveyFrame: SurveyFrame
    private lateinit var pageLayout: LinearLayout
    private lateinit var nextButton: Button
    private lateinit var backButton: Button
    private lateinit var quitButton: Button

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Binding Program Lifecycle Listener
        val serverId = ConfirmitServer.UK.serverId
        val programKey = "<Program Key>"
        TriggerSDK.setCallback(serverId, programKey, this)

        // Initialize Survey Frame
        surveyFrame = SurveyFrame()
        // Binding Survey Lifecycle Listener to be notified events
        surveyFrame.surveyFrameLifeCycleListener = this
    }

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View {
        val root = LinearLayout(context)
        root.orientation = LinearLayout.VERTICAL

        // This layout will contain questions view
        pageLayout = LinearLayout(context)
        pageLayout.orientation = LinearLayout.VERTICAL

        val buttons = LinearLayout(context)
        buttons.orientation = LinearLayout.HORIZONTAL

        backButton = Button(context)
        backButton.text = "Back"
        backButton.setOnClickListener(this)

        quitButton = Button(context)
        quitButton.text = "Quit"
        quitButton.setOnClickListener(this)

        nextButton = Button(context)
        nextButton.text = "Next"
        nextButton.setOnClickListener(this)

        buttons.addView(backButton)
        buttons.addView(quitButton)
        buttons.addView(nextButton)

        root.addView(pageLayout)
        root.addView(buttons)

        return root
    }

    override fun onClick(v: View) {
        // Perform survey navigation
        if (v.equals(nextButton)) {
            surveyFrame.next()
        } else if (v.equals(backButton)) {
            surveyFrame.back()
        } else if (v.equals(quitButton)) {
            surveyFrame.quit(false)
        }
    }

    override fun onScenarioLoad(triggerInfo: TriggerInfo, exception: Exception?) {
        // On scenario script starts
    }

    override fun onWebSurveyStart(fragment: SurveyWebViewFragment) {
        // Show web survey
    }

    override fun onScenarioError(triggerInfo: TriggerInfo, exception: Exception) {
        // When scenario scripting contains error
    }

    override fun onSurveyDownloadCompleted(triggerInfo: TriggerInfo, surveyId: String, exception: Exception?) {
        // Survey download completed
    }

    override fun onSurveyStart(config: SurveyFrameConfig) {
        surveyFrame.load(config)
        surveyFrame.start()
    }

    override fun onAppFeedback(triggerInfo: TriggerInfo, data: Map<String, String?>) {
        // When AppFeedback action triggered
    }

    override fun onSurveyErrored(values: Map<String, String?>, exception: Exception) {
        showAlert("Survey contains error")
    }

    override fun onSurveyFinished(values: Map<String, String?>) {
        showAlert("Survey completed")
    }

    override fun onSurveyQuit(values: Map<String, String?>) {
        showAlert("Survey quit by user")
    }

    override fun onSurveyPageReady(page: SurveyPage) {
        // Clear question views
        pageLayout.removeAllViews()

        // Set visibilities for navigation buttons
        if (page.showForward) {
            nextButton.visibility = View.VISIBLE
        } else {
            nextButton.visibility = View.INVISIBLE
        }

        if (page.showBackward) {
            backButton.visibility = View.VISIBLE
        } else {
            backButton.visibility = View.INVISIBLE
        }

        val questions = page.questions
        // Loop through question in current survey page, and generate Views
        for (question in questions) {
            // If question type is TEXT
            if (question.nodeType == QuestionType.TEXT) {
                // Question model is passed to view for:
                // 1. To display the question
                // 2. Interaction like answering question
                val layout = TextQuestionLayout(activity!!, question as TextQuestion)
                pageLayout.addView(layout)
            }
            // ... More question type integrations
        }
    }

    private fun showAlert(message: String) {
        AlertDialog.Builder(this.activity!!).setMessage(message).create().show()
    }

    internal inner class TextQuestionLayout(context: Context, private val question: TextQuestion) :
        LinearLayout(context), TextWatcher {

        private val editText: EditText

        init {
            orientation = LinearLayout.VERTICAL

            // Retrieve question information from model
            val title = TextView(context)
            title.text = question.title.get()

            editText = EditText(context)
            editText.addTextChangedListener(this)
            editText.setText(question.getValue())

            this.addView(title)
            this.addView(editText)
        }

        override fun beforeTextChanged(s: CharSequence, start: Int, count: Int, after: Int) {}

        override fun onTextChanged(s: CharSequence, start: Int, before: Int, count: Int) {}

        override fun afterTextChanged(s: Editable) {
            // Update question value when there is update from UI
            question.setValue(s.toString())
        }
    }
}
```

#### iOS

```swift
class ViewController: UIViewController {
    private var surveyFrame: SurveyFrame!
    private var contentLayout: UIStackView!
    private var pageLayout: UIStackView!
    private var buttonLayout: UIStackView!
    private var nextButton: UIButton!
    private var backButton: UIButton!
    private var quitButton: UIButton!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        createViews()
        
        // Binding Program Lifecycle Listener
        let serverId = ConfirmitServer.uk.serverId
        let programKey = "<Program Key>"
        TriggerSDK.setCallback(serverId: serverId, programKey: programKey, callback: self)

        // Initialize Survey Frame
        surveyFrame = SurveyFrame()
        // Binding Survey Lifecycle Listener to be notified events
        surveyFrame.delegate = self
    }
    
    private func createViews() {
        let bound = view.bounds
        contentLayout = UIStackView(frame: CGRect(x: 40, y: 40, width: bound.width - 80, height: 400))
        contentLayout.axis = .vertical
        
        pageLayout = UIStackView()
        pageLayout.axis = .vertical
        
        buttonLayout = UIStackView()
        buttonLayout.axis = .horizontal
        buttonLayout.distribution = .fillEqually
        
        nextButton = createNavButton(title: "Next", tag: 0)
        backButton = createNavButton(title: "Back", tag: 1)
        quitButton = createNavButton(title: "Quit", tag: 2)
        
        buttonLayout.addArrangedSubview(backButton)
        buttonLayout.addArrangedSubview(quitButton)
        buttonLayout.addArrangedSubview(nextButton)
        
        contentLayout.addArrangedSubview(pageLayout)
        contentLayout.addArrangedSubview(buttonLayout)
        
        view.addSubview(contentLayout)
    }
    
    @objc func onNavButtonPressed(sender: UIButton!) {
        switch sender.tag {
        case 0:
            surveyFrame.next()
        case 1:
            surveyFrame.back()
        case 2:
            surveyFrame.quit(upload: false)
        default:
            break
        }
    }
    
    private func createNavButton(title: String, tag: Int) -> UIButton {
        let button = UIButton(type: .roundedRect)
        button.setTitle(title, for: .normal)
        button.tag = tag
        button.addTarget(self, action: #selector(onNavButtonPressed(sender:)), for: .touchUpInside)
        
        return button
    }
    
    private func showAlert(message: String) {
        let alertController = UIAlertController(title: message, message: "", preferredStyle: .alert)
        alertController.addAction(UIAlertAction(title: "OK", style: .default))
        present(alertController, animated: true, completion: nil)
    }
}

extension ViewController: ProgramCallback {
    func onScenarioLoad(triggerInfo: TriggerInfo, error: Error?) {
        // On scenario script starts
    }
    
    func onScenarioError(triggerInfo: TriggerInfo, error: Error) {
        // When scenario scripting contains error
    }
    
    func onSurveyDownloadCompleted(triggerInfo: TriggerInfo, surveyId: String, error: Error?) {
        // Survey download completed
    }

    func onWebSurveyStart(surveyWebView: SurveyWebViewController) {
        // Show web survey
    }
    
    func onSurveyStart(config: SurveyFrameConfig) {
        try! surveyFrame.load(config: config) // This is example. In your project, error should be handled
        surveyFrame.start()
    }
    
    func onAppFeedback(triggerInfo: TriggerInfo, data: [String: String?]) {
        // When AppFeedback action triggered
    }
}

extension ViewController: SurveyFrameDelegate {
    func onSurveyPageReady(page: SurveyPage) {
        // Clear question views
        pageLayout.arrangedSubviews.forEach { $0.removeFromSuperview() }
        
        // Set visibilities for navigation buttons
        nextButton.isHidden = !page.showForward
        backButton.isHidden = !page.showBackward
        
        let questions = page.questions
        // Loop through question in current survey page, and generate Views
        for question in questions {
            // If question type is TEXT
            if question.nodeType == .text {
                // Question model is passed to view for:
                // 1. To display the question
                // 2. Interaction like answering question
                let textQuestion = TextQuestionLayout()
                textQuestion.setup(question: question as! TextQuestion)
                pageLayout.addArrangedSubview(textQuestion)
            }
            
            // ... More question type integrations
        }
    }
    
    func onSurveyErrored(values: [String: String?], error: Error) {
        showAlert(message: "Survey contains error")
    }
    
    func onSurveyFinished(values: [String: String?]) {
        showAlert(message: "Survey completed")
    }
    
    func onSurveyQuit(values: [String: String?]) {
        showAlert(message: "Survey quit by user")
    }
}

class TextQuestionLayout: UIView, UITextFieldDelegate {
    private var question: TextQuestion!
    
    func setup(question: TextQuestion) {
        self.question = question
        
        let label = UILabel(frame: CGRect(x: 0, y: 0, width: 100, height: 50))
        label.font = UIFont.systemFont(ofSize: 16)
        label.text = question.title.get()
        
        let textField = UITextField(frame: CGRect(x: 0, y: 70, width: 300, height: 200))
        textField.font = UIFont.systemFont(ofSize: 16)
        textField.borderStyle = .roundedRect
        textField.delegate = self
        
        addSubview(label)
        addSubview(textField)
    }
    
    func textFieldDidEndEditing(_ textField: UITextField) {
        question.setValue(value: textField.text)
    }
}
```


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

Custom Data can be passed from the Digital Feedback scenario and accessed within the survey using the `GetCustomData` scripting function. Unlike respondent values, these values will not be saved to the respondent database.

```kotlin
// Android Example
val config: SurveyFrameConfig = ...
// Set
config.customData["<Value Key>"] = "<Value>"
// Access
val currentValue = config.customData["<Value Key>"]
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


## Load / Start Survey Without Trigger

To load the survey, the SDK needs to download the survey package from server.

#### Android

```kotlin
// Using Kotlin Coroutines

// - Your Forsta Plus server
val serverId = ConfirmitServer.UK.serverId
// - Your survey / project ID
val surveyId = "<Survey ID - p00000000>"
// - Proceed download
val result = SurveySDK.downloadSurveyAsync(serverId, surveyId).await()
if (result.result) {
    // Your survey is ready to use!
} else {
    // Survey package download failed
}

// NOTE: SDK also provides synchronous method
SurveySDK.downloadSurvey(serverId, surveyId)
```

#### iOS

```swift
// - Your Forsta Plus server
let serverId = ConfirmitServer.us.serverId
// - Your survey / project ID
let surveyId = "<Survey ID - p00000000>"
// - Proceed download
SurveySDK.downloadSurvey(serverId: serverId, surveyId: surveyId) { (result, error) in
    if(result) {
        // Your survey is ready to use!
    } else {
        // Survey package download failed
    }
}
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
