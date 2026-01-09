`SdkQuestionNumericView` displays Numeric question node where users can enter integer or decimal values using a numeric keyboard.

## Appearance

<img src="https://forstaglobal.github.io/DigitalFeedbackMobileSDK/assets/numeric-demo.png" style="width: 360px">

## Basic Usage

### Android

```kotlin
import com.confirmit.mobilesdk.components.dialogs.questionViews.SdkQuestionNumericView
import com.confirmit.mobilesdk.ui.questions.NumericQuestion
import android.graphics.Color

class MySurveyActivity : Activity(), SurveyFrameCallback {
    
    override fun onSurveyPageReady(page: SurveyPage) {
        for (question in page.questions) {
            if (question is NumericQuestion) {
                val numericView = SdkQuestionNumericView(this, question)
                numericView.themeColor = Color.BLUE
                numericView.setup()
                questionContainer.addView(numericView)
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
            if let numericQuestion = question as? NumericQuestion {
                let numericView = SdkQuestionNumericView(question: numericQuestion)
                numericView.themeColor = .systemBlue
                numericView.setup()
                questionStackView.addArrangedSubview(numericView)
            }
        }
    }
}
```

## Properties

| Property | Type (Android / iOS) | Description |
|----------|----------------------|-------------|
| `question` | `NumericQuestion` | The numeric question object containing validation rules and current value |
| `themeColor` | `Int` / `UIColor` | Accent color for text field underline when focused |

## Methods

### setup()

Initializes and configures the text field with the question text and current value.
