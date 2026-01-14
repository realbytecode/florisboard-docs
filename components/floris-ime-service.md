# FlorisImeService

**Location**: `app/src/main/kotlin/dev/patrickgold/florisboard/FlorisImeService.kt`

## Purpose

FlorisImeService is the main InputMethodService that serves as the entry point for the Android IME. It manages the keyboard lifecycle, renders the Compose UI, handles AI integration, and coordinates screen capture functionality.

## Key Responsibilities

- Manage IME lifecycle (create, show, hide, destroy)
- Render Compose UI in InputMethodService window
- Handle AI button presses and text processing
- Manage screen capture for AI context
- Provide static access to current InputConnection
- Handle inline suggestions (Android 11+)
- Process configuration changes

## Class Diagram

```mermaid
classDiagram
    class FlorisImeService {
        <<Service>>
        -inputFeedbackController: InputFeedbackController
        -activeEditorInfo: FlorisEditorInfo
        -inputWindowView: View?
        +onCreateInputView(): View
        +onStartInputView(info, restarting)
        +onFinishInputView(finishingInput)
        +processTextWithAi()
        +onScreenCaptured(bitmap)
    }

    class LifecycleInputMethodService {
        <<abstract>>
        +lifecycleScope: CoroutineScope
        +viewModelStore: ViewModelStore
    }

    class ScreenCaptureListener {
        <<interface>>
        +onScreenCaptured(bitmap: Bitmap)
        +onScreenCaptureFailed(error: String)
    }

    class Companion {
        <<object>>
        +FlorisImeServiceReference: WeakReference
        +onAiSuggestKeyPress()
        +currentInputConnection(): InputConnection?
        +launchSettings()
        +showUi()
        +hideUi()
    }

    FlorisImeService --|> LifecycleInputMethodService
    FlorisImeService ..|> ScreenCaptureListener
    FlorisImeService --> Companion : has
```

## Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created: onCreate()

    Created --> InputViewCreated: onCreateInputView()
    InputViewCreated --> InputStarted: onStartInputView()
    InputStarted --> InputFinished: onFinishInputView()
    InputFinished --> InputStarted: onStartInputView()
    InputFinished --> Destroyed: onDestroy()

    InputStarted --> WindowShown: onWindowShown()
    WindowShown --> WindowHidden: onWindowHidden()
    WindowHidden --> WindowShown: onWindowShown()

    Destroyed --> [*]

    note right of InputStarted
        Keyboard is visible
        and accepting input
    end note
```

## Sequence Diagram: IME Startup

```mermaid
sequenceDiagram
    participant System as Android System
    participant FIS as FlorisImeService
    participant FA as FlorisApplication
    participant EI as EditorInstance
    participant KM as KeyboardManager
    participant TM as ThemeManager

    System->>FIS: onCreate()
    FIS->>FA: Initialize managers (lazy)
    FIS->>FIS: FlorisImeServiceReference = this

    System->>FIS: onCreateInputView()
    FIS->>FIS: Create ComposeView
    FIS->>TM: observeTheme()

    System->>FIS: onStartInputView(EditorInfo)
    FIS->>EI: handleStartInputView()
    FIS->>KM: reevaluateInputShiftState()
    Note over FIS: Keyboard now visible
```

## Sequence Diagram: AI Text Processing

```mermaid
sequenceDiagram
    participant User
    participant KM as KeyboardManager
    participant FIS as FlorisImeService
    participant SCM as ScreenCaptureManager
    participant AM as AiManager
    participant ASP as AiSuggestionProvider

    User->>KM: Press AI key (-401)
    KM->>FIS: onAiSuggestKeyPress()
    FIS->>FIS: processTextWithAi()

    alt Has selected text
        FIS->>FIS: Get selection from EditorInstance
        FIS->>FIS: Build tone from KeyboardManager
        FIS->>AM: generateTextResponse(text, tone)
    else No selection
        FIS->>FIS: requestHideSelf()
        FIS->>FIS: delay(300ms)
        FIS->>SCM: captureScreen()

        alt Screenshot success
            SCM-->>FIS: onScreenCaptured(bitmap)
            FIS->>FIS: Downscale to 720px max
            FIS->>AM: generateResponse(bitmap, promptId)
        else Screenshot failed
            SCM-->>FIS: onScreenCaptureFailed(error)
            FIS->>FIS: Show error toast
        end
    end

    AM-->>FIS: onResult(response)
    FIS->>ASP: setSuggestion(response)
    Note over FIS: AI suggestion appears in Smartbar
```

## Compose UI Structure

```mermaid
flowchart TD
    subgraph ComposeView
        A[FlorisImeTheme]
        A --> B[ProvideLocalizedResources]
        B --> C[CompositionLocalProvider]
        C --> D{ImeUiMode}

        D -->|TEXT| E[TextInputLayout]
        D -->|MEDIA| F[MediaInputLayout]
        D -->|CLIPBOARD| G[ClipboardInputLayout]

        E --> H[Smartbar]
        E --> I[Keyboard Rows]
    end
```

## Static Access Pattern

```kotlin
// WeakReference for lifecycle safety
private var FlorisImeServiceReference = WeakReference<FlorisImeService?>(null)

companion object {
    fun currentInputConnection(): InputConnection? {
        return FlorisImeServiceReference.get()?.currentInputConnection
    }

    fun onAiSuggestKeyPress() {
        FlorisImeServiceReference.get()?.processTextWithAi()
    }
}
```

### Why WeakReference?
- IME service can be destroyed by system at any time
- WeakReference allows garbage collection
- Prevents memory leaks from static references

## Extension Points

### Adding a New UI Mode

1. Add to `ImeUiMode` enum
2. Create layout Composable
3. Add case in `ImeUiContent`:
```kotlin
when (uiMode) {
    ImeUiMode.MY_MODE -> MyModeLayout()
}
```

### Handling Custom Key Events

Override in FlorisImeService:
```kotlin
override fun onKeyDown(keyCode: Int, event: KeyEvent): Boolean {
    // Custom handling
    return super.onKeyDown(keyCode, event)
}
```

## Integration Points

| Component | Interaction |
|-----------|-------------|
| `KeyboardManager` | Receives key events via companion |
| `EditorInstance` | Handles text field interactions |
| `AiManager` | Processes AI requests |
| `ScreenCaptureManager` | Captures screenshots |
| `ThemeManager` | Provides theme for UI |
| `InputFeedbackController` | Haptic/audio feedback |

## Design Rationale

### Compose in InputMethodService
- Declarative UI matches keyboard's state-driven nature
- Easy to apply dynamic themes
- Consistent with settings UI

### Companion Object for Static Access
- `KeyboardManager` needs to trigger AI from key handler
- No direct reference to service instance
- WeakReference prevents leaks

### Screen Capture Flow
1. Hide keyboard first (avoid capturing keyboard)
2. Small delay for UI to settle
3. Capture screen
4. Downscale for model efficiency
5. Pass to AiManager

### Thread Considerations
```kotlin
// AI callbacks may not be on main thread
lifecycleScope.launch {
    withContext(Dispatchers.Main) {
        AiSuggestionProviderInstance.provider.setSuggestion(response)
    }
}
```
