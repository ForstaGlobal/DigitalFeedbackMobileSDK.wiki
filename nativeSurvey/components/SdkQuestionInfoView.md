`SdkQuestionInfoView` displays Info question node within a survey.

## Appearance

<img src="https://forstaglobal.github.io/DigitalFeedbackMobileSDK/assets/info-demo.png" style="width: 360px">

## Basic Usage

### Android

```kotlin
import com.confirmit.mobilesdk.components.dialogs.questionViews.SdkQuestionInfoView
import com.confirmit.mobilesdk.ui.questions.InfoQuestion

class MySurveyActivity : Activity(), SurveyFrameCallback {
    
    override fun onSurveyPageReady(page: SurveyPage) {
        for (question in page.questions) {
            if (question is InfoQuestion) {
                val infoView = SdkQuestionInfoView(this, question)
                infoView.setup()
                questionContainer.addView(infoView)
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
            if let infoQuestion = question as? InfoQuestion {
                let infoView = SdkQuestionInfoView(question: infoQuestion)
                infoView.setup()
                questionStackView.addArrangedSubview(infoView)
            }
        }
    }
}
```

## Properties

| Property | Type (Android / iOS) | Description |
|----------|----------------------|-------------|
| `question` | `InfoQuestion` | The info question object containing text to display |
| `themeColor` | `Int` / `UIColor` | Theme accent color (not used in InfoView but inherited) |

## Methods

### setup()

Initializes and configures the view with the question text.

