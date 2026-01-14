# KeyboardManager

**Location**: `app/src/main/kotlin/dev/patrickgold/florisboard/ime/keyboard/KeyboardManager.kt`

## Purpose

KeyboardManager is the core input processing component that handles keyboard state, layout computation, key event processing, and coordinates with other managers to process user input.

## Key Responsibilities

- Process key press events (down, up, repeat)
- Manage keyboard state (mode, shift state, caps lock)
- Compute keyboard layouts based on current subtype
- Handle special keys (delete, enter, space, arrows)
- Manage input event dispatching
- Coordinate with NlpManager for suggestions
- Handle swipe gestures and actions

## Class Diagram

```mermaid
classDiagram
    class KeyboardManager {
        <<Manager>>
        -prefs: FlorisPreferenceModel
        -scope: CoroutineScope
        +layoutManager: LayoutManager
        +resources: KeyboardManagerResources
        +activeState: ObservableKeyboardState
        +inputEventDispatcher: InputEventDispatcher
        +activeEvaluator: StateFlow~ComputingEvaluator~
        +selectedToneContext: String
        +selectedToneStyle: String
        +onInputKeyDown(data: KeyData)
        +onInputKeyUp(data: KeyData)
        +onInputKeyRepeat(data: KeyData)
        -updateActiveEvaluators()
        -reevaluateInputShiftState()
    }

    class ObservableKeyboardState {
        <<observable>>
        +keyboardMode: KeyboardMode
        +inputShiftState: InputShiftState
        +isComposingEnabled: Boolean
        +isIncognitoMode: Boolean
        +snapshot(): KeyboardState
    }

    class LayoutManager {
        +computeKeyboardAsync(): Deferred~Keyboard~
    }

    class InputEventDispatcher {
        +keyEventReceiver: InputKeyEventReceiver
        +repeatableKeyCodes: IntArray
        +send(event: KeyEvent)
    }

    class ComputingEvaluator {
        <<interface>>
        +evaluate(data: KeyData): TextKeyData
    }

    KeyboardManager --> ObservableKeyboardState : manages
    KeyboardManager --> LayoutManager : uses
    KeyboardManager --> InputEventDispatcher : owns
    KeyboardManager ..|> InputKeyEventReceiver : implements
    KeyboardManager --> ComputingEvaluator : produces
```

## State Management

KeyboardManager maintains state through `ObservableKeyboardState`:

```mermaid
stateDiagram-v2
    [*] --> CHARACTERS

    state KeyboardMode {
        CHARACTERS --> SYMBOLS : 123 key
        SYMBOLS --> CHARACTERS : ABC key
        SYMBOLS --> SYMBOLS2 : 1/2 key
        SYMBOLS2 --> SYMBOLS : 2/2 key
        CHARACTERS --> NUMERIC : number field
        CHARACTERS --> PHONE : phone field
    }

    state InputShiftState {
        UNSHIFTED --> SHIFTED_MANUAL : shift tap
        SHIFTED_MANUAL --> CAPS_LOCK : double tap
        CAPS_LOCK --> UNSHIFTED : shift tap
        SHIFTED_MANUAL --> UNSHIFTED : after char
    }
```

### Key State Properties

| Property | Type | Description |
|----------|------|-------------|
| `keyboardMode` | `KeyboardMode` | Current keyboard layout mode |
| `inputShiftState` | `InputShiftState` | Shift/caps state |
| `isComposingEnabled` | `Boolean` | Whether composing region is active |
| `isIncognitoMode` | `Boolean` | Private mode (no learning) |
| `keyVariation` | `KeyVariation` | Email, URI, password variations |

## Sequence Diagram: Key Processing

```mermaid
sequenceDiagram
    participant User
    participant IED as InputEventDispatcher
    participant KM as KeyboardManager
    participant EI as EditorInstance
    participant NM as NlpManager

    User->>IED: Touch key
    IED->>KM: onInputKeyDown(keyData)

    alt Character Key
        KM->>EI: commitChar(char)
        KM->>KM: reevaluateInputShiftState()
        KM->>NM: resetSuggestions()
    else Delete Key
        KM->>EI: deleteBackwards()
    else Shift Key
        KM->>KM: toggleShiftState()
    else Mode Switch
        KM->>KM: activeState.keyboardMode = newMode
    end

    KM->>KM: updateActiveEvaluators()
```

## Extension Points

### Adding a New Key Code

1. Define in `KeyCode.kt`:
```kotlin
const val MY_NEW_KEY = -500
```

2. Handle in `KeyboardManager.onInputKeyDown()`:
```kotlin
KeyCode.MY_NEW_KEY -> {
    // Custom logic
}
```

### Adding a New Keyboard Mode

1. Add to `KeyboardMode` enum
2. Create layout JSON in `assets/ime/keyboard/`
3. Update `LayoutManager.computeKeyboardAsync()`

## Integration Points

| Component | Interaction |
|-----------|-------------|
| `FlorisImeService` | Receives AI button events |
| `EditorInstance` | Commits text, handles selection |
| `NlpManager` | Triggers suggestion updates |
| `SubtypeManager` | Reacts to language/layout changes |
| `ThemeManager` | Keyboard appearance |

## Design Rationale

### Why a Single Manager?
KeyboardManager consolidates input handling to:
- Ensure consistent state across operations
- Simplify coordination between input and state
- Provide single point for key event handling

### StateFlow for Evaluators
Evaluators are exposed via StateFlow because:
- Layout computation is async
- UI needs to react to evaluator changes
- Multiple consumers (keyboard, smartbar)

### Tone Selection State
`selectedToneContext` and `selectedToneStyle` are stored here because:
- They affect AI text rewriting
- Need to persist across keyboard sessions
- Used by both keyboard UI and AI processing
