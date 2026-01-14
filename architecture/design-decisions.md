# Design Decisions

This document explains key architectural decisions and their trade-offs.

## 1. Manager Pattern vs. Dependency Injection

**Decision**: Use Manager pattern with lazy context extensions instead of Hilt/Dagger.

```mermaid
flowchart LR
    subgraph Current["Manager Pattern"]
        A1[Context] --> A2["keyboardManager()"]
        A2 --> A3[Lazy Singleton]
    end

    subgraph Alternative["Hilt DI"]
        B1[@Inject] --> B2[Generated Code]
        B2 --> B3[Scoped Instance]
    end
```

### Rationale
- **Simplicity**: No annotation processing overhead
- **Control**: Explicit initialization order in FlorisApplication
- **IME Lifecycle**: InputMethodService has unusual lifecycle that complicates DI scoping
- **Existing Codebase**: FlorisBoard was designed this way from the start

### Trade-offs
| Pros | Cons |
|------|------|
| No build-time code generation | Manual dependency wiring |
| Simple to understand | Harder to test (no automatic mocking) |
| Faster builds | Global state via singletons |

---

## 2. StateFlow for Reactive State

**Decision**: Use Kotlin StateFlow over LiveData for new code.

```mermaid
flowchart TD
    subgraph StateFlow
        SF[StateFlow] --> |collectAsState| C1[Compose]
        SF --> |collectIn| C2[Coroutine Scope]
    end

    subgraph LiveData
        LD[LiveData] --> |observeAsState| C3[Compose]
        LD --> |observeForever| C4[Lifecycle Observer]
    end
```

### Rationale
- **Coroutine Integration**: StateFlow is part of kotlinx.coroutines
- **Null Safety**: StateFlow always has a value (no null checks)
- **Backpressure**: Conflated by default, always latest value
- **Testing**: Easier to test with coroutine test utilities

### Current State
- New code uses StateFlow
- Legacy code still uses LiveData (migration ongoing)
- Both work with Compose via conversion functions

---

## 3. Jetpack Compose for IME UI

**Decision**: Use Compose for keyboard UI, not traditional Views.

```mermaid
flowchart LR
    subgraph Compose
        A1[Declarative] --> A2[Less Boilerplate]
        A2 --> A3[Easier Theming]
    end

    subgraph Views
        B1[Imperative] --> B2[More Control]
        B2 --> B3[Better Performance?]
    end
```

### Rationale
- **Declarative UI**: Keyboard state drives UI automatically
- **Theme System**: Snygg integrates naturally with Compose
- **Consistency**: Same framework for settings and keyboard
- **Modern**: Active development and improvements from Google

### Performance Considerations
- Initial load time slightly higher
- Recomposition is efficient for keyboard updates
- Key touch handling requires careful optimization

---

## 4. On-Device AI vs. Cloud API

**Decision**: Use MediaPipe GenAI for on-device LLM inference.

```mermaid
flowchart TD
    subgraph OnDevice["On-Device (Chosen)"]
        A1[Gemma Model] --> A2[MediaPipe]
        A2 --> A3[Local Inference]
    end

    subgraph Cloud["Cloud API"]
        B1[User Input] --> B2[Network Request]
        B2 --> B3[Remote Server]
        B3 --> B4[Response]
    end
```

### Rationale
- **Privacy**: Keyboard input is sensitive; never leaves device
- **Offline**: Works without internet connection
- **Latency**: No network round-trip (after model load)
- **Cost**: No per-request API costs

### Trade-offs
| On-Device | Cloud |
|-----------|-------|
| Privacy-preserving | More powerful models |
| Works offline | Always up-to-date |
| ~3GB model download | Pay per request |
| Device CPU/GPU usage | Server-side compute |

---

## 5. Snygg Theming System

**Decision**: Custom CSS-like theming instead of standard Android themes.

```mermaid
classDiagram
    class SnyggStylesheet {
        <<core>>
        +rules: List~SnyggRule~
        +parse(json): SnyggStylesheet
    }

    class SnyggRule {
        <<data class>>
        +selector: String
        +properties: Map
    }

    class ThemeManager {
        <<Manager>>
        +activeThemeInfo: LiveData
        +updateActiveTheme()
    }

    ThemeManager --> SnyggStylesheet : loads
    SnyggStylesheet --> SnyggRule : contains
```

### Rationale
- **Flexibility**: CSS-like selectors for fine-grained control
- **User Customization**: Users can create/edit themes easily
- **Separation**: Theme files separate from code
- **Dynamic**: Runtime theme switching without restart

### Example Snygg Properties
```
background, foreground, borderColor, borderWidth
fontSize, fontFamily, fontWeight, fontStyle
shape, shadowElevation, padding
```

---

## 6. Provider Architecture for Suggestions

**Decision**: Pluggable provider interface for different suggestion sources.

```mermaid
classDiagram
    class SuggestionProvider {
        <<interface>>
        +suggest(): List~Candidate~
        +forcesSuggestionOn: Boolean
    }

    class LatinLanguageProvider {
        +suggest()
    }

    class HanShapeBasedLanguageProvider {
        +suggest()
    }

    class EmojiSuggestionProvider {
        +suggest()
    }

    class AiSuggestionProvider {
        +suggest()
    }

    SuggestionProvider <|.. LatinLanguageProvider
    SuggestionProvider <|.. HanShapeBasedLanguageProvider
    SuggestionProvider <|.. EmojiSuggestionProvider
    SuggestionProvider <|.. AiSuggestionProvider
```

### Rationale
- **Extensibility**: Easy to add new suggestion sources
- **Separation**: Each provider handles one concern
- **Priority**: NlpManager controls assembly order
- **Testing**: Providers can be tested in isolation

### Extension Point
To add a new suggestion source:
1. Implement `SuggestionProvider` interface
2. Register in `NlpManager.providers`
3. Configure priority in `assembleCandidates()`

---

## 7. WeakReference for Service Access

**Decision**: Use WeakReference for static access to FlorisImeService.

```kotlin
private var FlorisImeServiceReference = WeakReference<FlorisImeService?>(null)

companion object {
    fun currentInputConnection(): InputConnection? {
        return FlorisImeServiceReference.get()?.currentInputConnection
    }
}
```

### Rationale
- **Lifecycle Safety**: IME service can be destroyed by system
- **Memory**: WeakReference allows GC if service is destroyed
- **Static Access**: Needed for companion object methods

### Alternative Considered
- Event bus / callback system (more complex)
- Context extension only (not always available)

---

## Summary

| Decision | Pattern | Key Benefit |
|----------|---------|-------------|
| Manager Pattern | Lazy singletons | Simplicity |
| StateFlow | Reactive state | Coroutine integration |
| Compose UI | Declarative | Theme integration |
| On-Device AI | MediaPipe | Privacy |
| Snygg Theming | CSS-like | User customization |
| Provider Architecture | Interface | Extensibility |
| WeakReference | Memory safety | Lifecycle handling |
