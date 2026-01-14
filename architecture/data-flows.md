# Data Flows

This document describes the key data flows in GemmaBoard using Mermaid diagrams.

## 1. Text Input Flow

How a key press becomes text in the active text field.

```mermaid
sequenceDiagram
    participant User
    participant TIL as TextInputLayout
    participant IED as InputEventDispatcher
    participant KM as KeyboardManager
    participant EI as EditorInstance
    participant IC as InputConnection

    User->>TIL: Touch key 'A'
    TIL->>IED: sendDown(keyData)
    IED->>KM: onInputKeyDown(keyData)
    KM->>KM: evaluateKeyData()
    KM->>EI: commitChar('a')
    EI->>IC: commitText("a", 1)
    IC-->>User: Text appears in field
```

### Key Classes Involved

| Class | Role |
|-------|------|
| `TextInputLayout` | Compose UI handling touch events |
| `InputEventDispatcher` | Dispatches key events, handles repeat |
| `KeyboardManager` | Core input processing logic |
| `EditorInstance` | Manages connection to text field |
| `InputConnection` | Android API for text manipulation |

## 2. Suggestion Flow

How text changes trigger suggestion updates.

```mermaid
flowchart TD
    A[Text Change] --> B[EditorInstance.activeContentFlow]
    B --> C[KeyboardManager.resetSuggestions]
    C --> D[NlpManager.suggest]

    D --> E{Provider Type}
    E -->|Latin| F[LatinLanguageProvider]
    E -->|Han| G[HanShapeBasedLanguageProvider]
    E -->|Emoji| H[EmojiSuggestionProvider]
    E -->|Clipboard| I[ClipboardSuggestionProvider]
    E -->|AI| J[AiSuggestionProvider]

    F --> K[internalSuggestions]
    G --> K
    H --> K
    I --> K
    J --> K

    K --> L[assembleCandidates]
    L --> M[activeCandidatesFlow]
    M --> N[CandidatesRow UI]
```

### Suggestion Priority

```mermaid
flowchart LR
    subgraph Priority["Candidate Assembly Order"]
        direction TB
        AI[AI Suggestions] --> Clip[Clipboard]
        Clip --> Emoji[Emoji]
        Emoji --> Lang[Language Provider]
    end
```

## 3. AI Suggestion Flow

How the AI button triggers on-device inference.

```mermaid
sequenceDiagram
    participant User
    participant KM as KeyboardManager
    participant FIS as FlorisImeService
    participant SCM as ScreenCaptureManager
    participant AM as AiManager
    participant ASP as AiSuggestionProvider
    participant SB as Smartbar

    User->>KM: Press AI_SUGGEST key (-401)
    KM->>FIS: onAiSuggestKeyPress()
    FIS->>FIS: processTextWithAi()

    alt Has selected text
        FIS->>AM: generateTextResponse(text, tone)
    else No selection - use screenshot
        FIS->>FIS: hideKeyboard()
        FIS->>SCM: captureScreen()
        SCM-->>FIS: onScreenCaptured(bitmap)
        FIS->>AM: generateResponse(bitmap, promptId)
    end

    AM->>AM: LlmInference.generateResponseAsync()
    AM-->>FIS: onResult(response)
    FIS->>ASP: setSuggestion(response)
    ASP->>ASP: emit via StateFlow
    Note over SB: NlpManager detects change
    SB->>SB: Display AI suggestion with star icon
    User->>SB: Tap suggestion
    SB->>FIS: commitText(aiResponse)
```

### AI Manager State Machine

```mermaid
stateDiagram-v2
    [*] --> Uninitialized
    Uninitialized --> LoadingAllowlist: initialize()
    LoadingAllowlist --> ModelNotFound: Model file missing
    LoadingAllowlist --> InitializingLLM: Model found
    InitializingLLM --> Ready: LlmInference created
    InitializingLLM --> Error: Exception
    Ready --> Processing: generateResponse()
    Processing --> Ready: Response complete
    Processing --> Error: Inference error
    ModelNotFound --> [*]
    Error --> [*]
```

## 4. Theme Application Flow

How themes are loaded and applied to the keyboard UI.

```mermaid
sequenceDiagram
    participant User
    participant Settings
    participant TM as ThemeManager
    participant EM as ExtensionManager
    participant Snygg as SnyggStylesheet
    participant UI as Keyboard UI

    User->>Settings: Select theme
    Settings->>TM: prefs.theme.dayThemeId = newId
    TM->>TM: updateActiveTheme()
    TM->>EM: getExtensionById(themeId)
    EM-->>TM: ThemeExtension
    TM->>TM: Load stylesheet from extension
    TM->>Snygg: Parse stylesheet
    Snygg-->>TM: SnyggStylesheet
    TM->>TM: _activeThemeInfo.postValue()
    Note over UI: Compose observes LiveData
    UI->>UI: Recompose with new theme
```

### Theme Resolution

```mermaid
flowchart TD
    A[Theme Mode] --> B{Mode Type}
    B -->|Always Day| C[dayThemeId]
    B -->|Always Night| D[nightThemeId]
    B -->|Follow System| E{System Dark Mode?}
    B -->|Follow Time| F{Current Time}

    E -->|Yes| D
    E -->|No| C

    F -->|Sunrise-Sunset| C
    F -->|Sunset-Sunrise| D

    C --> G[Load Theme Extension]
    D --> G
    G --> H[Apply SnyggStylesheet]
```

## 5. Keyboard State Flow

How keyboard state changes propagate through the system.

```mermaid
flowchart TD
    subgraph Triggers
        A1[User input]
        A2[Editor focus]
        A3[Subtype change]
        A4[Preference change]
    end

    subgraph State["ObservableKeyboardState"]
        B1[keyboardMode]
        B2[inputShiftState]
        B3[isComposingEnabled]
        B4[isIncognitoMode]
    end

    subgraph Effects
        C1[Layout recomputation]
        C2[Evaluator update]
        C3[UI recomposition]
    end

    A1 --> State
    A2 --> State
    A3 --> State
    A4 --> State

    State --> C1
    State --> C2
    State --> C3
```

### Keyboard Mode Transitions

```mermaid
stateDiagram-v2
    [*] --> CHARACTERS: Default
    CHARACTERS --> SYMBOLS: Symbol key
    SYMBOLS --> CHARACTERS: ABC key
    SYMBOLS --> SYMBOLS2: More symbols
    SYMBOLS2 --> SYMBOLS: Back
    CHARACTERS --> NUMERIC: Number field focus
    CHARACTERS --> PHONE: Phone field focus
    NUMERIC --> CHARACTERS: Text field focus
    PHONE --> CHARACTERS: Text field focus
```
