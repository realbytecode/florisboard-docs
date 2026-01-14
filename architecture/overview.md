# Architecture Overview

GemmaBoard (formerly FlorisBoard) is an open-source Android keyboard (IME) with on-device AI capabilities, built with Kotlin and Jetpack Compose.

## System Architecture

```mermaid
graph TD
    subgraph "Android System"
        IMM[InputMethodManager]
    end

    subgraph "GemmaBoard Application"
        FIS[FlorisImeService]
        FA[FlorisApplication]

        subgraph "Core Managers"
            KM[KeyboardManager]
            NM[NlpManager]
            AM[AiManager]
            TM[ThemeManager]
            EI[EditorInstance]
            SM[SubtypeManager]
        end

        subgraph "UI Layer"
            TIL[TextInputLayout]
            SB[Smartbar]
            CR[CandidatesRow]
        end

        subgraph "Library Modules"
            LK[lib:kotlin]
            LA[lib:android]
            LC[lib:color]
            LS[lib:snygg]
            LN[lib:native]
        end
    end

    IMM <--> FIS
    FA --> KM
    FA --> NM
    FA --> TM
    FA --> EI
    FA --> SM

    FIS --> KM
    FIS --> EI
    FIS --> AM
    FIS --> NM

    KM --> NM
    KM --> EI
    NM --> CR
    TIL --> KM
    SB --> NM
    TM --> LS
    LS --> LA
    LS --> LC
    LS --> LK
    LA --> LK
```

## Entry Points

### FlorisApplication
The application singleton that initializes all managers lazily. Provides global access via context extension functions.

```kotlin
// Access pattern
val keyboardManager by context.keyboardManager()
val nlpManager by context.nlpManager()
```

### FlorisImeService
The main InputMethodService that:
- Handles keyboard lifecycle (show/hide)
- Renders Compose UI in IME window
- Processes AI button presses
- Manages screen capture for AI features

```mermaid
sequenceDiagram
    participant System as Android System
    participant FIS as FlorisImeService
    participant KM as KeyboardManager
    participant EI as EditorInstance

    System->>FIS: onCreateInputView()
    FIS->>FIS: setupComposeView()
    System->>FIS: onStartInputView(EditorInfo)
    FIS->>EI: handleStartInputView()
    FIS->>KM: reevaluateInputShiftState()
    Note over FIS: Keyboard is now visible
```

## Architectural Patterns

### Manager Pattern
Core functionality is organized into Manager classes:

| Manager | Responsibility |
|---------|---------------|
| KeyboardManager | Input handling, layout computation, key events |
| NlpManager | Suggestion pipeline, provider orchestration |
| AiManager | LLM inference, model lifecycle |
| ThemeManager | Theme loading, Snygg stylesheet management |
| EditorInstance | Text field connection, cursor/selection |
| SubtypeManager | Language/layout switching |

### Reactive State with StateFlow
Managers expose state via Kotlin StateFlow for reactive UI updates:

```mermaid
flowchart LR
    State[StateFlow] --> Collect[collectAsState]
    Collect --> Compose[Composable UI]
    Compose --> Recompose[Automatic Recomposition]
```

### Context Extension Functions
Dependency access without traditional DI framework:

```kotlin
// Defined in FlorisApplication.kt
fun Context.keyboardManager() = lazy { ... }
fun Context.nlpManager() = lazy { ... }
```

## Module Dependency Graph

```mermaid
%%{
  init: {
    'theme': 'neutral'
  }
}%%

graph LR
  subgraph :lib
    :lib:snygg["snygg"]
    :lib:android["android"]
    :lib:color["color"]
    :lib:kotlin["kotlin"]
    :lib:native["native"]
  end
  :lib:snygg --> :lib:android
  :lib:snygg --> :lib:color
  :lib:snygg --> :lib:kotlin
  :lib:android --> :lib:kotlin
  :lib:color --> :lib:android
  :lib:color --> :lib:kotlin
  :app --> :lib:android
  :app --> :lib:color
  :app --> :lib:kotlin
  :app --> :lib:native
  :app --> :lib:snygg

classDef android-library fill:#3BD482,stroke:#fff,stroke-width:2px,color:#fff;
classDef kotlin-jvm fill:#8150FF,stroke:#fff,stroke-width:2px,color:#fff;
classDef android-application fill:#2C4162,stroke:#fff,stroke-width:2px,color:#fff;
class :lib:snygg android-library
class :lib:android android-library
class :lib:color android-library
class :lib:kotlin kotlin-jvm
class :app android-application
class :lib:native android-library

```
## Module Overview

| Module | Type | Purpose |
|--------|------|---------|
| `:app` | Android App | Main IME application |
| `:lib:kotlin` | JVM Library | Pure Kotlin utilities |
| `:lib:android` | Android Library | Android framework utilities |
| `:lib:color` | Android Library | Material 3 color palettes |
| `:lib:snygg` | Android Library | CSS-like styling system |
| `:lib:native` | Android Library | JNI/Rust bindings |

## Key Technologies

- **Jetpack Compose** - UI framework for both keyboard and settings
- **Kotlin Coroutines** - Async operations with structured concurrency
- **StateFlow** - Reactive state management
- **Room Database** - Local persistence (clipboard history, user dictionary)
- **MediaPipe GenAI** - On-device LLM inference (Gemma models)
- **Snygg** - Custom CSS-like theming system