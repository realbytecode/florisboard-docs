# ThemeManager

**Location**: `app/src/main/kotlin/dev/patrickgold/florisboard/ime/theme/ThemeManager.kt`

## Purpose

ThemeManager handles keyboard theme loading, caching, and application. It integrates with the Snygg styling system and ExtensionManager to provide dynamic theming capabilities.

## Key Responsibilities

- Load and cache theme configurations
- Manage day/night theme switching
- Evaluate active theme based on mode
- Provide theme info to UI components
- Support theme preview in settings
- Handle wallpaper-based theming

## Class Diagram

```mermaid
classDiagram
    class ThemeManager {
        <<Manager>>
        -prefs: FlorisPreferenceModel
        -extensionManager: ExtensionManager
        -scope: CoroutineScope
        -cachedThemeInfos: MutableList~ThemeInfo~
        +indexedThemeConfigs: LiveData~Map~
        +activeThemeInfo: LiveData~ThemeInfo~
        +previewThemeId: ExtensionComponentName?
        +previewThemeInfo: ThemeInfo?
        +updateActiveTheme()
        -evaluateActiveThemeName(): ExtensionComponentName
    }

    class ThemeInfo {
        <<data class>>
        +name: ExtensionComponentName
        +stylesheet: SnyggStylesheet
        +config: ThemeExtensionComponent
    }

    class ThemeExtension {
        <<Extension>>
        +meta: ExtensionMeta
        +themes: List~ThemeExtensionComponent~
    }

    class ThemeExtensionComponent {
        <<data class>>
        +id: String
        +label: String
        +stylesheetPath: String
    }

    class SnyggStylesheet {
        <<Snygg>>
        +rules: List~SnyggRule~
        +query(element): SnyggPropertySet
    }

    ThemeManager --> ThemeInfo : produces
    ThemeManager --> ThemeExtension : loads
    ThemeInfo --> SnyggStylesheet : contains
    ThemeExtension --> ThemeExtensionComponent : contains
```

## State Management

```mermaid
flowchart TD
    subgraph Preferences
        A1[theme.mode]
        A2[theme.dayThemeId]
        A3[theme.nightThemeId]
    end

    subgraph ThemeManager
        B1[evaluateActiveThemeName]
        B2[Load ThemeExtension]
        B3[Parse SnyggStylesheet]
        B4[Create ThemeInfo]
        B5[activeThemeInfo LiveData]
    end

    subgraph UI
        C1[FlorisImeTheme]
        C2[Keyboard Composables]
    end

    A1 --> B1
    A2 --> B1
    A3 --> B1
    B1 --> B2 --> B3 --> B4 --> B5
    B5 --> C1 --> C2
```

## Theme Mode Resolution

```mermaid
flowchart TD
    A[Theme Mode] --> B{Mode Type}

    B -->|ALWAYS_DAY| C[dayThemeId]
    B -->|ALWAYS_NIGHT| D[nightThemeId]
    B -->|FOLLOW_SYSTEM| E{System Dark Mode?}
    B -->|FOLLOW_TIME| F{Current Time}

    E -->|Yes| D
    E -->|No| C

    F -->|6:00-18:00| C
    F -->|18:00-6:00| D

    C --> G[Load Theme]
    D --> G
    G --> H[Apply to UI]
```

## Sequence Diagram: Theme Loading

```mermaid
sequenceDiagram
    participant User
    participant Settings
    participant TM as ThemeManager
    participant EM as ExtensionManager
    participant Snygg as SnyggStylesheet

    User->>Settings: Select theme
    Settings->>TM: prefs.theme.dayThemeId = newId
    Note over TM: LiveData observer triggered

    TM->>TM: updateActiveTheme()
    TM->>TM: evaluateActiveThemeName()
    TM->>TM: Check cache

    alt Cache hit
        TM->>TM: Use cached ThemeInfo
    else Cache miss
        TM->>EM: getExtensionById(themeId)
        EM-->>TM: ThemeExtension
        TM->>TM: Find theme component
        TM->>Snygg: Parse stylesheet JSON
        Snygg-->>TM: SnyggStylesheet
        TM->>TM: Create ThemeInfo
        TM->>TM: Add to cache
    end

    TM->>TM: _activeThemeInfo.postValue(info)
    Note over Settings: UI recomposes with new theme
```

## Sequence Diagram: Theme Preview

```mermaid
sequenceDiagram
    participant User
    participant ThemeEditor
    participant TM as ThemeManager
    participant UI as Keyboard

    User->>ThemeEditor: Open theme
    ThemeEditor->>TM: previewThemeId = selectedId
    Note over TM: Triggers updateActiveTheme()
    TM->>TM: Use preview theme (bypasses mode)
    TM->>TM: _activeThemeInfo.postValue(preview)
    UI->>UI: Recompose with preview theme

    User->>ThemeEditor: Close editor
    ThemeEditor->>TM: previewThemeId = null
    TM->>TM: Restore normal theme evaluation
```

## Snygg Integration

```mermaid
classDiagram
    class SnyggStylesheet {
        +rules: List~SnyggRule~
        +query(element, state): SnyggPropertySet
    }

    class SnyggRule {
        +selector: String
        +properties: SnyggPropertySet
    }

    class SnyggPropertySet {
        +background: SnyggValue?
        +foreground: SnyggValue?
        +fontSize: SnyggValue?
        +shape: SnyggValue?
    }

    class FlorisImeUi {
        <<object>>
        +Keyboard: SnyggElement
        +Key: SnyggElement
        +Smartbar: SnyggElement
    }

    SnyggStylesheet --> SnyggRule : contains
    SnyggRule --> SnyggPropertySet : defines
    FlorisImeUi --> SnyggStylesheet : queries
```

### Theme Query Example
```kotlin
// In Composable
val themeQuery = rememberSnyggThemeQuery()
val keyStyle = themeQuery.query(FlorisImeUi.Key)

// Apply styles
SnyggBox(
    style = keyStyle,
    modifier = Modifier.fillMaxSize()
)
```

## Extension Points

### Adding a New Theme

1. Create theme extension directory:
```
extensions/mytheme/
├── extension.json
└── stylesheet.json
```

2. Extension config:
```json
{
  "id": "com.example.mytheme",
  "themes": [{
    "id": "main",
    "label": "My Theme",
    "stylesheetPath": "stylesheet.json"
  }]
}
```

3. Stylesheet:
```json
{
  "rules": [
    {
      "selector": "keyboard",
      "properties": {
        "background": "#1a1a1a"
      }
    }
  ]
}
```

### Custom Theme Mode

1. Add to `ThemeMode` enum
2. Update `evaluateActiveThemeName()`:
```kotlin
ThemeMode.MY_MODE -> {
    // Custom logic to determine theme
}
```

## Integration Points

| Component | Interaction |
|-----------|-------------|
| `ExtensionManager` | Loads theme extensions |
| `FlorisImeTheme` | Provides theme to UI |
| `Snygg` | Parses and applies styles |
| Preferences | Stores theme selections |

## Design Rationale

### LiveData for Theme Info
```kotlin
val activeThemeInfo: LiveData<ThemeInfo>
```
- Settings UI uses `observeAsState()`
- Lifecycle-aware observation
- Works with both View and Compose

### Theme Caching
```kotlin
private val cachedThemeInfos = mutableListOf<ThemeInfo>()
```
- Stylesheet parsing is expensive
- Cache reduces theme switch latency
- Cleared when themes are reloaded

### Preview Theme Override
```kotlin
previewThemeInfo?.let { previewThemeInfo ->
    _activeThemeInfo.postValue(previewThemeInfo)
    return@withLock
}
```
- Preview bypasses normal mode evaluation
- Enables live preview in theme editor
- Temporary override, not persisted

### Mutex for Thread Safety
```kotlin
private val activeThemeGuard = Mutex(locked = false)

fun updateActiveTheme() = scope.launch {
    activeThemeGuard.withLock {
        // Theme loading logic
    }
}
```
- Prevents concurrent theme updates
- Ensures consistent state
- Uses coroutine Mutex (not ReentrantLock)
