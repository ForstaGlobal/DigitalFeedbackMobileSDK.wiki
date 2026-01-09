`SdkQuestionMultiView` displays Multi choice question node where users can select multiple answers from a list of options.

## Appearance

<img src="https://forstaglobal.github.io/DigitalFeedbackMobileSDK/assets/multi-demo.png" style="width: 360px">

## Basic Usage

### Android

```kotlin
import com.confirmit.mobilesdk.components.dialogs.questionViews.SdkQuestionMultiView
import com.confirmit.mobilesdk.ui.questions.MultiQuestion
import android.graphics.Color

class MySurveyActivity : Activity(), SurveyFrameCallback {
    
    override fun onSurveyPageReady(page: SurveyPage) {
        for (question in page.questions) {
            if (question is MultiQuestion) {
                val multiView = SdkQuestionMultiView(this, question)
                multiView.themeColor = Color.BLUE
                multiView.setup()
                questionContainer.addView(multiView)
            }
        }
    }
}
```

### iOS

```swift
import ConfirmitMobileSDK

class SurveyViewController: UIViewController, SurveyFrameDelegate {
    
    func onSurveyPageReady(page: SurveyPage) {
        for question in page.questions {
            if let multiQuestion = question as? MultiQuestion {
                let multiView = SdkQuestionMultiView(question: multiQuestion)
                multiView.themeColor = .systemBlue
                multiView.setup()
                questionStackView.addArrangedSubview(multiView)
            }
        }
    }
}
```

## Properties

| Property | Type (Android / iOS) | Description |
|----------|----------------------|-------------|
| `question` | `MultiQuestion` | The multi-choice question object containing answers and current selections |
| `themeColor` | `Int` / `UIColor` | Accent color for checked checkboxes |

## Methods

### setup()

Initializes and configures the view with question text, checkboxes, and current selection states.
