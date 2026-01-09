The Digital Feedback Mobile SDK provides a set of libraries to support developers in building their own UI components to display survey questions.

This guide demonstrates how to create a custom survey view (similar to `SdkDialog`) that:
1. Implements a complete layout with navigation buttons and question views
2. Handles survey lifecycle events with `SurveyFrameLifecycleListener`
3. Creates custom question view components

## 1. Creating a Custom Survey View

This section shows how to build a reusable survey view component that manages the survey lifecycle, navigation, and question rendering.

### Android

Create a custom `LinearLayout` that contains the survey UI and handles lifecycle events:

```kotlin
class CustomSurveyView(
    context: Context,
    private val config: SurveyFrameConfig,
    @ColorInt private val themeColor: Int
) : LinearLayout(context), SurveyFrameLifecycleListener, View.OnClickListener {

    private val surveyFrame = SurveyFrame()
    private val pageLayout: LinearLayout
    private val nextButton: Button
    private val backButton: Button
    private val quitButton: Button

    interface OnSurveyActionListener {
        fun onSurveyCompleted()
        fun onSurveyError(exception: Exception)
        fun onSurveyQuit()
    }

    var actionListener: OnSurveyActionListener? = null

    init {
        orientation = VERTICAL
        
        // Create question container
        pageLayout = LinearLayout(context)
        pageLayout.orientation = VERTICAL
        
        // Create button container
        val buttonContainer = LinearLayout(context)
        buttonContainer.orientation = HORIZONTAL
        
        backButton = Button(context)
        backButton.text = "Back"
        backButton.setOnClickListener(this)
        
        quitButton = Button(context)
        quitButton.text = "Quit"
        quitButton.setOnClickListener(this)
        
        nextButton = Button(context)
        nextButton.text = "Next"
        nextButton.setTextColor(themeColor)
        nextButton.setOnClickListener(this)
        
        buttonContainer.addView(backButton)
        buttonContainer.addView(quitButton)
        buttonContainer.addView(nextButton)
        
        addView(pageLayout, LayoutParams(LayoutParams.MATCH_PARENT, 0, 1f))
        addView(buttonContainer, LayoutParams(LayoutParams.MATCH_PARENT, LayoutParams.WRAP_CONTENT))
        
        // Initialize and start survey
        surveyFrame.surveyFrameLifeCycleListener = this
        surveyFrame.load(config)
        surveyFrame.start()
    }

    override fun onClick(v: View) {
        when (v) {
            nextButton -> surveyFrame.next()
            backButton -> surveyFrame.back()
            quitButton -> surveyFrame.quit(false)
        }
    }

    override fun onSurveyPageReady(page: SurveyPage) {
        // Clear previous questions
        pageLayout.removeAllViews()
        
        // Update button visibility
        nextButton.visibility = if (page.showForward) VISIBLE else INVISIBLE
        backButton.visibility = if (page.showBackward) VISIBLE else INVISIBLE
        
        // Add question views
        for (question in page.questions) {
            when (question.nodeType) {
                QuestionType.TEXT -> {
                    val questionView = SdkQuestionTextView(requireContext(), question as TextQuestion)
                    // OR Fully Custom View
                    // val questionView = TextQuestionLayout(requireContext(), question as TextQuestion)
                    pageLayout.addView(questionView)
                }
                // Add other question types as needed
            }
        }
    }

    override fun onSurveyErrored(values: Map<String, String?>, exception: Exception) {
        actionListener?.onSurveyError(exception)
    }

    override fun onSurveyFinished(values: Map<String, String?>) {
        actionListener?.onSurveyCompleted()
    }

    override fun onSurveyQuit(values: Map<String, String?>) {
        actionListener?.onSurveyQuit()
    }
}
```

**Usage with ProgramCallback:**

```kotlin
class MyActivity : Activity(), ProgramCallback {
    
    override fun onSurveyStart(config: SurveyFrameConfig) {
        val surveyView = CustomSurveyView(this, config, Color.BLUE)
        surveyView.actionListener = object : CustomSurveyView.OnSurveyActionListener {
            override fun onSurveyCompleted() {
                Toast.makeText(this@MyActivity, "Survey completed!", Toast.LENGTH_SHORT).show()
            }
            
            override fun onSurveyError(exception: Exception) {
                Toast.makeText(this@MyActivity, "Error: ${exception.message}", Toast.LENGTH_SHORT).show()
            }
            
            override fun onSurveyQuit() {
                finish()
            }
        }
        
        setContentView(surveyView)
    }
}
```

### iOS

Create a custom `UIView` that contains the survey UI and handles lifecycle events:

```swift
protocol CustomSurveyViewDelegate: AnyObject {
    func onSurveyCompleted()
    func onSurveyError(error: Error)
    func onSurveyQuit()
}

class CustomSurveyView: UIView, SurveyFrameDelegate {
    private let surveyFrame = SurveyFrame()
    private let pageLayout = UIStackView()
    private let buttonLayout = UIStackView()
    private let nextButton = UIButton(type: .system)
    private let backButton = UIButton(type: .system)
    private let quitButton = UIButton(type: .system)
    private let themeColor: UIColor
    
    weak var delegate: CustomSurveyViewDelegate?
    
    init(config: SurveyFrameConfig, themeColor: UIColor) {
        self.themeColor = themeColor
        super.init(frame: .zero)
        
        setupViews()
        
        // Initialize and start survey
        surveyFrame.delegate = self
        try? surveyFrame.load(config: config)
        surveyFrame.start()
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    private func setupViews() {
        let contentLayout = UIStackView()
        contentLayout.axis = .vertical
        contentLayout.distribution = .fill
        contentLayout.translatesAutoresizingMaskIntoConstraints = false
        
        // Setup page layout
        pageLayout.axis = .vertical
        pageLayout.spacing = 16
        
        // Setup button layout
        buttonLayout.axis = .horizontal
        buttonLayout.distribution = .fillEqually
        buttonLayout.spacing = 8
        
        backButton.setTitle("Back", for: .normal)
        backButton.addTarget(self, action: #selector(onBackTapped), for: .touchUpInside)
        
        quitButton.setTitle("Quit", for: .normal)
        quitButton.addTarget(self, action: #selector(onQuitTapped), for: .touchUpInside)
        
        nextButton.setTitle("Next", for: .normal)
        nextButton.setTitleColor(themeColor, for: .normal)
        nextButton.addTarget(self, action: #selector(onNextTapped), for: .touchUpInside)
        
        buttonLayout.addArrangedSubview(backButton)
        buttonLayout.addArrangedSubview(quitButton)
        buttonLayout.addArrangedSubview(nextButton)
        
        contentLayout.addArrangedSubview(pageLayout)
        contentLayout.addArrangedSubview(buttonLayout)
        
        addSubview(contentLayout)
        
        NSLayoutConstraint.activate([
            contentLayout.topAnchor.constraint(equalTo: topAnchor),
            contentLayout.leadingAnchor.constraint(equalTo: leadingAnchor),
            contentLayout.trailingAnchor.constraint(equalTo: trailingAnchor),
            contentLayout.bottomAnchor.constraint(equalTo: bottomAnchor)
        ])
    }
    
    @objc private func onNextTapped() {
        surveyFrame.next()
    }
    
    @objc private func onBackTapped() {
        surveyFrame.back()
    }
    
    @objc private func onQuitTapped() {
        surveyFrame.quit(upload: false)
    }
    
    // MARK: - SurveyFrameDelegate
    
    func onSurveyPageReady(page: SurveyPage) {
        // Clear previous questions
        pageLayout.arrangedSubviews.forEach { $0.removeFromSuperview() }
        
        // Update button visibility
        nextButton.isHidden = !page.showForward
        backButton.isHidden = !page.showBackward
        
        // Add question views
        for question in page.questions {
            switch question.nodeType {
            case .text:
                let textQuestion = SdkQuestionTextView(question: question as! TextQuestion)
                // OR Fully Custom View
                // let textQuestion = TextQuestionLayout()
                textQuestion.setup(question: question as! TextQuestion)
                pageLayout.addArrangedSubview(questionView)
            // Add other question types as needed
            default:
                break
            }
        }
    }
    
    func onSurveyErrored(page: SurveyPage, values: [String: String?], error: Error) {
        delegate?.onSurveyError(error: error)
    }
    
    func onSurveyFinished(page: SurveyPage, values: [String: String?]) {
        delegate?.onSurveyCompleted()
    }
    
    func onSurveyQuit(values: [String: String?]) {
        delegate?.onSurveyQuit()
    }
}
```

**Usage in ViewController:**

```swift
class MyViewController: UIViewController, ProgramCallback, CustomSurveyViewDelegate {
    
    func onSurveyStart(config: SurveyFrameConfig) {
        let surveyView = CustomSurveyView(config: config, themeColor: .systemBlue)
        surveyView.delegate = self
        surveyView.translatesAutoresizingMaskIntoConstraints = false
        
        view.addSubview(surveyView)
        
        NSLayoutConstraint.activate([
            surveyView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor),
            surveyView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
            surveyView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
            surveyView.bottomAnchor.constraint(equalTo: view.bottomAnchor)
        ])
    }
    
    // MARK: - CustomSurveyViewDelegate
    
    func onSurveyCompleted() {
        let alert = UIAlertController(title: "Survey completed!", message: nil, preferredStyle: .alert)
        alert.addAction(UIAlertAction(title: "OK", style: .default))
        present(alert, animated: true)
    }
    
    func onSurveyError(error: Error) {
        let alert = UIAlertController(title: "Error", message: error.localizedDescription, preferredStyle: .alert)
        alert.addAction(UIAlertAction(title: "OK", style: .default))
        present(alert, animated: true)
    }
    
    func onSurveyQuit() {
        dismiss(animated: true)
    }
}
```

### React Native

> Note: Built-in UI components are not currently supported for React Native.

Create a reusable `CustomSurveyView` component that manages survey lifecycle:

```javascript
const CustomSurveyView = ({ config, themeColor, onCompleted, onError, onQuit }) => {
    const [questions, setQuestions] = useState([]);
    const [showFinished, setShowFinished] = useState({ finished: false, message: '' });
    const [pageControl, setPageControl] = useState();

    useEffect(() => {
        // Start survey when component mounts
        const { serverId, programKey, surveyId } = config;
        SurveySdk.startSurvey(serverId, programKey, surveyId, {}, {});

        // Setup lifecycle listeners
        const pageReady = SurveyFrameManager.setOnSurveyPageReady(handlePageReady);
        const finished = SurveyFrameManager.setOnSurveyFinished(handleSurveyFinished);
        const errored = SurveyFrameManager.setOnSurveyErrored(handleSurveyErrored);
        const quit = SurveyFrameManager.setOnSurveyQuit(handleSurveyQuit);

        return () => {
            pageReady.remove();
            finished.remove();
            errored.remove();
            quit.remove();
        };
    }, [config]);

    const handlePageReady = async (control) => {
        setShowFinished({ finished: false, message: '' });
        setPageControl(control);
        
        // Fetch questions for current page
        const fetchedQuestions = await control.getQuestion();
        setQuestions(fetchedQuestions);
    };

    const handleSurveyFinished = async (data) => {
        setShowFinished({ finished: true, message: 'Thank you!' });
        setTimeout(() => onCompleted?.(), 3000);
    };

    const handleSurveyErrored = async (data) => {
        setShowFinished({ finished: true, message: 'Sorry, an error occurred' });
        setTimeout(() => onError?.(data), 3000);
    };

    const handleSurveyQuit = (data) => {
        onQuit?.();
    };

    const handleNext = async () => {
        if (pageControl) {
            await pageControl.next();
        }
    };

    const handleBack = async () => {
        if (pageControl) {
            await pageControl.back();
        }
    };

    const handleQuit = async () => {
        if (pageControl && !showFinished.finished) {
            await pageControl.quit(true);
        } else {
            onQuit?.();
        }
    };

    const renderQuestions = () => {
        if (!pageControl) return null;

        return questions.map((question) => {
            switch (question.nodeType) {
                case NodeType.Text:
                    // Custom View
                    return (
                        <QuestionTextView 
                            key={question.id} 
                            info={question} 
                            pageControl={pageControl} 
                        />
                    );
                // Add other question types as needed
                default:
                    return null;
            }
        });
    };

    if (showFinished.finished) {
        return (
            <View style={styles.container}>
                <View style={styles.finishedView}>
                    <Text style={styles.finishedText}>{showFinished.message}</Text>
                </View>
            </View>
        );
    }

    return (
        <View style={styles.container}>
            <View style={styles.closeButton}>
                <Button title="Close" onPress={handleQuit} color="#ff0000" />
            </View>
            <ScrollView style={styles.content}>
                {renderQuestions()}
            </ScrollView>
            <View style={styles.buttonContainer}>
                {pageControl?.showBackward && (
                    <Button 
                        title={pageControl.backwardText} 
                        onPress={handleBack} 
                    />
                )}
                {pageControl?.showForward && (
                    <Button 
                        title={pageControl.forwardText} 
                        onPress={handleNext}
                        color={themeColor}
                    />
                )}
            </View>
        </View>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#fff'
    },
    closeButton: {
        padding: 16,
        alignItems: 'flex-end'
    },
    content: {
        flex: 1,
        paddingHorizontal: 16
    },
    buttonContainer: {
        flexDirection: 'row',
        justifyContent: 'space-between',
        padding: 16
    },
    finishedView: {
        flex: 1,
        justifyContent: 'center',
        alignItems: 'center'
    },
    finishedText: {
        fontSize: 18,
        fontWeight: '500'
    }
});
```

**Usage in parent component:**

```javascript
const HomeView = () => {
    const [showSurvey, setShowSurvey] = useState(false);
    const [surveyConfig, setSurveyConfig] = useState(null);

    useEffect(() => {
        const surveyStart = TriggerManager.setOnSurveyStart(handleSurveyStart);
        return () => surveyStart.remove();
    }, []);

    const handleSurveyStart = (config) => {
        setSurveyConfig(config);
        setShowSurvey(true);
    };

    const handleSurveyCompleted = () => {
        Alert.alert('Success', 'Survey completed!');
        setShowSurvey(false);
    };

    const handleSurveyError = (error) => {
        Alert.alert('Error', 'Something went wrong');
        setShowSurvey(false);
    };

    const handleSurveyQuit = () => {
        setShowSurvey(false);
    };

    return (
        <View style={{ flex: 1 }}>
            {showSurvey && surveyConfig && (
                <CustomSurveyView
                    config={surveyConfig}
                    themeColor="#007AFF"
                    onCompleted={handleSurveyCompleted}
                    onError={handleSurveyError}
                    onQuit={handleSurveyQuit}
                />
            )}
        </View>
    );
};
```

## 2. Implementing Custom Question View

This section demonstrates how to create a custom question view component for text input questions.

### Android

```kotlin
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
```

**Usage in `onSurveyPageReady`:**

```kotlin
override fun onSurveyPageReady(page: SurveyPage) {
    pageLayout.removeAllViews()
    
    val questions = page.questions
    for (question in questions) {
        if (question.nodeType == QuestionType.TEXT) {
            val layout = TextQuestionLayout(activity!!, question as TextQuestion)
            pageLayout.addView(layout)
        }
        // ... Handle other question types
    }
}
```

### iOS

```swift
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

**Usage in `onSurveyPageReady`:**

```swift
func onSurveyPageReady(page: SurveyPage) {
    pageLayout.arrangedSubviews.forEach { $0.removeFromSuperview() }
    
    let questions = page.questions
    for question in questions {
        if question.nodeType == .text {
            let textQuestion = TextQuestionLayout()
            textQuestion.setup(question: question as! TextQuestion)
            pageLayout.addArrangedSubview(textQuestion)
        }
        // ... Handle other question types
    }
}
```

### React Native

```javascript
const QuestionTextView = (props) => {
    const [text, setText] = useState('');
    const { pageControl } = props;

    useEffect(() => {
        async function fetchData() {
            // Fetch the current answer that is set and display it
            const answer = await pageControl.getText(props.info.id);
            setText(answer);
        }
        fetchData();
    }, [pageControl, props.info.id]);

    const onChangeText = async (text) => {
        setText(text);
        // Set the result to the question
        await pageControl.setText(props.info.id, text);
    };

    return (
        <View key={props.info.id}>
            <Text>{props.info.title}</Text>
            <TextInput
                value={text}
                multiline={true}
                numberOfLines={4}
                textAlignVertical={'top'}
                style={{ padding: 10, borderRadius: 8, borderColor: '#000000', borderWidth: 1 }}
                onChangeText={onChangeText}
            />
        </View>
    );
};
```

**Usage in `renderQuestion`:**

```javascript
const renderQuestion = () => {
    if (!pageControl) return [];
    
    const elements = [];
    for (const info of infos) {
        switch (info.nodeType) {
            case NodeType.Text: {
                elements.push(<QuestionTextView key={info.id} info={info} pageControl={pageControl} />);
                break;
            }
            // ... Handle other question types
        }
    }
    return elements;
};
```
