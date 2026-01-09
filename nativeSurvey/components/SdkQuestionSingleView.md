`SdkQuestionSingleView` displays Single choice question node where users can select one answer from multiple options.

## Appearance

<img src="https://forstaglobal.github.io/DigitalFeedbackMobileSDK/assets/single-demo.png" style="width: 360px">

## Basic Usage

### Android

```kotlin
import com.confirmit.mobilesdk.components.dialogs.questionViews.SdkQuestionSingleView
import com.confirmit.mobilesdk.ui.questions.SingleQuestion
import android.graphics.Color

class MySurveyActivity : Activity(), SurveyFrameCallback {
    
    override fun onSurveyPageReady(page: SurveyPage) {
        for (question in page.questions) {
            if (question is SingleQuestion) {
                val singleView = SdkQuestionSingleView(this, question)
                singleView.themeColor = Color.BLUE
                singleView.setup()
                questionContainer.addView(singleView)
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
            if let singleQuestion = question as? SingleQuestion {
                let singleView = SdkQuestionSingleView(question: singleQuestion)
                singleView.themeColor = .systemBlue
                singleView.setup()
                questionStackView.addArrangedSubview(singleView)
            }
        }
    }
}
```

## Properties

| Property | Type (Android / iOS) | Description |
|----------|----------------------|-------------|
| `question` | `SingleQuestion` | The single-choice question object containing answers and current selection |
| `themeColor` | `Int` / `UIColor` | Accent color for checked radio buttons and filled stars |

## Methods

### setup()

Initializes and configures the view with question text, answers, and current selection state.
