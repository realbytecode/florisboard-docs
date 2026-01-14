# EditorInstance

**Location**: `app/src/main/kotlin/dev/patrickgold/florisboard/ime/editor/EditorInstance.kt`

## Purpose

EditorInstance manages the connection between the keyboard and the active text field. It handles text insertion, deletion, selection, cursor movement, and maintains composing state for suggestions.

## Key Responsibilities

- Commit text to the active text field
- Handle selection and cursor position
- Manage composing region for suggestions
- Process auto-space and phantom space logic
- Handle clipboard operations
- Determine keyboard mode from field type

## Class Diagram

```mermaid
classDiagram
    class EditorInstance {
        <<Manager>>
        +autoSpace: AutoSpaceState
        +phantomSpace: PhantomSpaceState
        +massSelection: MassSelectionState
        +activeContent: EditorContent
        +activeContentFlow: StateFlow~EditorContent~
        +activeInfo: FlorisEditorInfo
        +handleStartInputView(info, isRestart)
        +handleSelectionUpdate(old, new, composing)
        +commitText(text: String)
        +commitChar(char: Char)
        +deleteBackwards()
        +performEnterAction()
    }

    class AbstractEditorInstance {
        <<abstract>>
        #handleStartInputView()
        #handleSelectionUpdate()
        #determineComposingEnabled()
    }

    class EditorContent {
        <<data class>>
        +text: CharSequence
        +selection: EditorRange
        +composing: EditorRange
    }

    class EditorRange {
        <<data class>>
        +start: Int
        +end: Int
        +isValid: Boolean
        +length: Int
    }

    class FlorisEditorInfo {
        <<data class>>
        +inputAttributes: InputAttributes
        +imeOptions: ImeOptions
        +packageName: String
    }

    class AutoSpaceState {
        +isActive: Boolean
        +setActiveAfterCommit()
        +setInactiveFromUpdate()
    }

    EditorInstance --|> AbstractEditorInstance
    EditorInstance --> EditorContent : manages
    EditorInstance --> FlorisEditorInfo : uses
    EditorInstance --> AutoSpaceState : owns
    EditorContent --> EditorRange : contains
```

## State Management

```mermaid
flowchart TD
    subgraph InputConnection
        A1[Text Field]
    end

    subgraph EditorInstance
        B1[activeContent]
        B2[activeContentFlow]
        B3[selection]
        B4[composing region]
    end

    subgraph Consumers
        C1[KeyboardManager]
        C2[NlpManager]
        C3[UI Components]
    end

    A1 <-->|InputConnection| B1
    B1 --> B2
    B2 --> C1
    B2 --> C2
    B2 --> C3
```

## Sequence Diagram: Text Commit

```mermaid
sequenceDiagram
    participant KM as KeyboardManager
    participant EI as EditorInstance
    participant IC as InputConnection
    participant NM as NlpManager

    KM->>EI: commitChar('a')

    alt Auto-space pending
        EI->>EI: Check autoSpace.isActive
        EI->>IC: commitText(" ", 1)
        EI->>EI: autoSpace.setInactive()
    end

    EI->>EI: Apply case transformation
    EI->>IC: commitText("a", 1)
    EI->>EI: Update activeContent
    EI->>EI: emit via activeContentFlow

    Note over NM: Flow collection triggered
    NM->>NM: resetSuggestions()
```

## Sequence Diagram: Selection Handling

```mermaid
sequenceDiagram
    participant System as Android
    participant FIS as FlorisImeService
    participant EI as EditorInstance
    participant KM as KeyboardManager

    System->>FIS: onUpdateSelection(old, new, composing)
    FIS->>EI: handleSelectionUpdate(old, new, composing)

    EI->>EI: autoSpace.setInactiveFromUpdate()
    EI->>EI: phantomSpace.setInactiveFromUpdate()

    alt Mass selection active
        EI->>EI: handleMassSelectionUpdate()
    else Normal update
        EI->>EI: Update activeContent
        EI->>EI: emit via activeContentFlow
    end

    EI->>KM: reevaluateInputShiftState()
```

## Auto-Space Logic

```mermaid
stateDiagram-v2
    [*] --> Inactive

    Inactive --> Active: Word committed
    Active --> Inactive: Next char typed
    Active --> Inactive: Cursor moved
    Active --> Inactive: Deletion

    note right of Active
        Space will be inserted
        before next character
    end note
```

### Auto-Space Rules
- Activated after committing a suggestion
- Inserts space before next character
- Deactivated by cursor movement or deletion
- Works with phantom space for smarter spacing

## Phantom Space Logic

```mermaid
stateDiagram-v2
    [*] --> Inactive

    Inactive --> Active: Character committed
    Active --> Consumed: Space/punctuation
    Active --> Inactive: Backspace
    Consumed --> Inactive: Next input

    note right of Active
        Holds potential space
        at word boundary
    end note
```

## Keyboard Mode Determination

```mermaid
flowchart TD
    A[onStartInputView] --> B{Input Type}
    B -->|TYPE_NUMBER| C[NUMERIC mode]
    B -->|TYPE_PHONE| D[PHONE mode]
    B -->|TYPE_TEXT| E{Variation?}

    E -->|EMAIL| F[KeyVariation.EMAIL]
    E -->|PASSWORD| G[KeyVariation.PASSWORD]
    E -->|URI| H[KeyVariation.URI]
    E -->|OTHER| I[KeyVariation.NORMAL]

    F --> J[CHARACTERS mode]
    G --> J
    H --> J
    I --> J
```

## Extension Points

### Custom Text Transformation

Override in EditorInstance:
```kotlin
private fun transformText(text: String): String {
    // Apply custom transformations
    return when (activeState.inputShiftState) {
        InputShiftState.CAPS_LOCK -> text.uppercase()
        InputShiftState.SHIFTED_MANUAL -> text.titlecase()
        else -> text
    }
}
```

### Custom Composing Logic

Override:
```kotlin
override fun determineComposingEnabled(): Boolean {
    return nlpManager.isSuggestionOn() && customCondition
}
```

## Integration Points

| Component | Interaction |
|-----------|-------------|
| `FlorisImeService` | Forwards selection updates |
| `KeyboardManager` | Commits text from key presses |
| `NlpManager` | Observes `activeContentFlow` |
| `InputConnection` | Android text field API |
| `ClipboardManager` | Paste operations |

## Design Rationale

### StateFlow for Content
```kotlin
val activeContentFlow: StateFlow<EditorContent>
```
- NlpManager needs reactive updates
- Multiple consumers (keyboard, suggestions)
- Backpressure handled by conflation

### Auto-Space/Phantom-Space Separation
- Auto-space: Explicit space after word
- Phantom-space: Potential space at boundary
- Different rules for different scenarios
- Cleaner logic separation

### Abstract Base Class
`AbstractEditorInstance` provides:
- Common text manipulation
- Selection handling framework
- Override points for customization

### Field Type Detection
```kotlin
val keyboardMode = when (editorInfo.inputAttributes.type) {
    InputAttributes.Type.NUMBER -> KeyboardMode.NUMERIC
    InputAttributes.Type.PHONE -> KeyboardMode.PHONE
    else -> KeyboardMode.CHARACTERS
}
```
- Automatic mode switching
- Respects field hints
- Better user experience
