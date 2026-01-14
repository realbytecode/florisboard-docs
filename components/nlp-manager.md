# NlpManager

**Location**: `app/src/main/kotlin/dev/patrickgold/florisboard/ime/nlp/NlpManager.kt`

## Purpose

NlpManager orchestrates the suggestion pipeline by coordinating multiple suggestion providers and assembling candidates for display in the Smartbar.

## Key Responsibilities

- Manage suggestion provider lifecycle
- Coordinate spell checking
- Assemble and prioritize suggestion candidates
- Integrate AI suggestions with traditional suggestions
- Handle composing region determination
- Preload language-specific resources

## Class Diagram

```mermaid
classDiagram
    class NlpManager {
        <<Manager>>
        -scope: CoroutineScope
        -clipboardSuggestionProvider: ClipboardSuggestionProvider
        -emojiSuggestionProvider: EmojiSuggestionProvider
        -aiSuggestionProvider: AiSuggestionProvider
        -providers: Map~String, ProviderInstanceWrapper~
        -internalSuggestions: List~SuggestionCandidate~
        +activeCandidatesFlow: StateFlow~List~
        +suggest(content: EditorContent)
        +spell(word: String): SpellingResult
        +preload(subtype: Subtype)
        +assembleCandidates()
        +isSuggestionOn(): Boolean
    }

    class SuggestionProvider {
        <<interface>>
        +suggest(subtype, content): List~Candidate~
        +forcesSuggestionOn: Boolean
    }

    class LatinLanguageProvider {
        +suggest()
        +spell()
    }

    class HanShapeBasedLanguageProvider {
        +suggest()
    }

    class EmojiSuggestionProvider {
        +suggest()
    }

    class AiSuggestionProvider {
        +currentSuggestion: StateFlow
        +setSuggestion(text: String)
    }

    class SuggestionCandidate {
        <<interface>>
        +text: String
        +secondaryText: String?
    }

    NlpManager --> SuggestionProvider : manages
    SuggestionProvider <|.. LatinLanguageProvider
    SuggestionProvider <|.. HanShapeBasedLanguageProvider
    SuggestionProvider <|.. EmojiSuggestionProvider
    SuggestionProvider <|.. AiSuggestionProvider
    NlpManager --> SuggestionCandidate : produces
```

## State Management

```mermaid
flowchart TD
    subgraph Inputs
        A1[EditorContent changes]
        A2[Clipboard changes]
        A3[AI suggestion ready]
        A4[Preference changes]
    end

    subgraph NlpManager
        B1[internalSuggestions]
        B2[assembleCandidates]
        B3[activeCandidatesFlow]
    end

    subgraph Output
        C1[CandidatesRow UI]
    end

    A1 --> B1
    A2 --> B2
    A3 --> B2
    A4 --> B2
    B1 --> B2
    B2 --> B3
    B3 --> C1
```

## Sequence Diagram: Suggestion Assembly

```mermaid
sequenceDiagram
    participant EC as EditorContent
    participant NM as NlpManager
    participant LP as LatinProvider
    participant EP as EmojiProvider
    participant AP as AiProvider
    participant CP as ClipboardProvider
    participant UI as CandidatesRow

    EC->>NM: activeContentFlow emits
    NM->>LP: suggest(subtype, content)
    LP-->>NM: List<Candidate>
    NM->>NM: internalSuggestions = result

    Note over NM: assembleCandidates triggered

    NM->>AP: currentSuggestion.value
    NM->>CP: getClipboardSuggestion()
    NM->>EP: getSuggestions()

    NM->>NM: Merge and prioritize
    NM->>NM: activeCandidates = merged

    UI->>UI: collectAsState() triggers recompose
```

## Provider Priority

When assembling candidates, providers are checked in this order:

```mermaid
flowchart LR
    A[1. AI Suggestion] --> B[2. Clipboard]
    B --> C[3. Emoji]
    C --> D[4. Language Provider]

    style A fill:#ff9
    style B fill:#9f9
    style C fill:#9ff
    style D fill:#f9f
```

| Priority | Provider | Condition |
|----------|----------|-----------|
| 1 (highest) | AI | When AI suggestion is available |
| 2 | Clipboard | When clipboard has recent text |
| 3 | Emoji | When emoji suggestions enabled |
| 4 | Language | Always (Latin, Han, etc.) |

## Extension Points

### Adding a New Suggestion Provider

1. Implement `SuggestionProvider` interface:
```kotlin
class MySuggestionProvider : SuggestionProvider {
    override suspend fun suggest(
        subtype: Subtype,
        content: EditorContent,
        ...
    ): List<SuggestionCandidate> {
        // Return suggestions
    }
}
```

2. Register in NlpManager:
```kotlin
private val myProvider = MySuggestionProvider(context)
```

3. Include in `assembleCandidates()`:
```kotlin
val mySuggestions = myProvider.getSuggestions()
// Add to candidates list
```

### Custom Candidate Types

Implement `SuggestionCandidate`:
```kotlin
class MyCandidate(
    override val text: String,
    val customData: Any
) : SuggestionCandidate
```

## Integration Points

| Component | Interaction |
|-----------|-------------|
| `KeyboardManager` | Triggers `resetSuggestions()` |
| `EditorInstance` | Provides `EditorContent` |
| `SubtypeManager` | Determines active provider |
| `AiSuggestionProvider` | Emits AI-generated text |
| `CandidatesRow` | Observes `activeCandidatesFlow` |

## Design Rationale

### Why Multiple Providers?
- Different input methods (Latin vs CJK) need different algorithms
- Emoji, clipboard, AI are orthogonal features
- Providers can be enabled/disabled independently

### StateFlow for Candidates
- UI needs reactive updates
- Backpressure handled by conflation
- Easy to test with coroutine test utilities

### Lazy Provider Initialization
```kotlin
providers.withLock {
    it[providerId]?.let { wrapper ->
        wrapper.createIfNecessary()
    }
}
```
- Providers loaded only when needed
- Reduces startup time
- Conserves memory for unused languages
