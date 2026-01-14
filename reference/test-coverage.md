# Test Coverage

This document provides an overview of the test coverage in GemmaBoard, identifying what's tested, what needs tests, and guidelines for writing new tests.

## Summary

| Category | Files | Areas Covered |
|----------|-------|---------------|
| Unit Tests | 8 | AI, Editor, Smartbar, Utilities |
| Instrumented Tests | 2 | IME Service |
| Library Tests | 12 | lib:snygg (comprehensive), lib:kotlin |
| **Total** | **22** | |

## Running Tests

```bash
# Run all unit tests
./gradlew test

# Run unit tests for specific module
./gradlew :app:test
./gradlew :lib:snygg:test

# Run instrumented tests (requires device/emulator)
./gradlew connectedAndroidTest

# Run tests with coverage report
./gradlew testDebugUnitTestCoverage
```

---

## Components WITH Tests

### App Module Tests

| Component | Test File | Coverage Level | What's Tested |
|-----------|-----------|----------------|---------------|
| AiManager | `AiManagerTest.kt` | ✅ Good | Prompts, edge cases, error handling, Unicode |
| TonePrompt | `TonePromptTest.kt` | ✅ Good | Serialization, templates, data class properties |
| FlorisImeService | `FlorisImeServiceInstrumentedTest.kt` | ✅ Good | AI text processing, double-press prevention |
| QuickActionArrangement | `QuickActionArrangementTest.kt` | ✅ Good | Contains, distinct behavior |
| EditorContent | `TextExtractionTest.kt` | ✅ Good | Text extraction, selection, boundaries |
| Strings | `StringsTest.kt` | ✅ Basic | String utilities |
| ExtensionAuthor | `ExtensionAuthorTest.kt` | ✅ Basic | Extension parsing |

### Library Tests

| Module | Test Files | Coverage Level |
|--------|------------|----------------|
| lib:snygg | 11 files | ✅ Excellent |
| lib:kotlin | 1 file | ⚠️ Minimal |

#### lib:snygg Tests (Comprehensive)
```
SnyggStylesheetTest.kt      - Stylesheet serialization/deserialization
SnyggStylesheetEditorTest.kt - Runtime editing
SnyggRuleTest.kt            - Rule parsing
SnyggThemeTest.kt           - Theme building
SnyggShapeValueTest.kt      - Shape values
SnyggPaddingValueTest.kt    - Padding values
SnyggAppearanceValueTest.kt - Appearance values
SnyggUriValueTest.kt        - URI values
SnyggSizeValueTest.kt       - Size values (dp, sp)
SnyggTextValueTest.kt       - Text values
SnyggFontValueTest.kt       - Font values
```

---

## Coverage Gaps (Priority Order)

### 🔴 Critical Priority (Core Functionality)

| Component | File | Why It Needs Tests |
|-----------|------|-------------------|
| **KeyboardManager** | `ime/keyboard/KeyboardManager.kt` | Core input handling, state transitions, layout computation, key events |
| **NlpManager** | `ime/nlp/NlpManager.kt` | Suggestion pipeline, provider orchestration, candidate assembly |

**Suggested Test Cases for KeyboardManager:**
- State transitions (CHARACTERS ↔ SYMBOLS ↔ NUMERIC)
- Key press handling (normal keys, special keys, modifiers)
- Layout switching (language change, mode change)
- Input shift state management
- Evaluator updates

**Suggested Test Cases for NlpManager:**
- Suggestion generation flow
- Provider priority ordering
- Candidate assembly with multiple providers
- AI suggestion integration
- Spell checking

### 🟡 High Priority (Important Features)

| Component | File | Why It Needs Tests |
|-----------|------|-------------------|
| **EditorInstance** | `ime/editor/EditorInstance.kt` | Text field connection, auto-space, phantom-space |
| **ThemeManager** | `ime/theme/ThemeManager.kt` | Theme loading, caching, mode switching |
| **AiSuggestionProvider** | `ime/nlp/AiSuggestionProvider.kt` | AI suggestion state, flow integration |

**Suggested Test Cases for EditorInstance:**
- Text commit operations
- Auto-space insertion logic
- Phantom-space behavior
- Delete operations (backwards, forwards, word)
- Selection handling

**Suggested Test Cases for ThemeManager:**
- Theme mode resolution (day/night/follow system)
- Theme caching behavior
- Preview mode override
- Extension loading

### 🟠 Medium Priority

| Component | File | Why It Needs Tests |
|-----------|------|-------------------|
| LatinLanguageProvider | `ime/nlp/latin/LatinLanguageProvider.kt` | Dictionary lookups, suggestions |
| InputEventDispatcher | `ime/keyboard/InputEventDispatcher.kt` | Event dispatch, key repeat |
| ScreenCaptureManager | `ime/ai/ScreenCaptureManager.kt` | Screen capture lifecycle |
| ExtensionManager | `lib/ext/ExtensionManager.kt` | Extension loading, validation |
| ModelDownloadManager | `ime/ai/ModelDownloadManager.kt` | Download state, progress |

---

## Test Patterns Used

### 1. JUnit 5 with Nested Classes

Organize related tests into nested classes for readability:

```kotlin
class AiManagerTest {
    @Nested
    @DisplayName("Text Response Generation")
    inner class TextResponseGeneration {
        @Test
        @DisplayName("Should handle empty text by calling error callback")
        fun testEmptyTextHandling() {
            // Test implementation
        }
    }

    @Nested
    @DisplayName("Error Handling")
    inner class ErrorHandling {
        @Test
        @DisplayName("Should handle null model gracefully")
        fun testNullModelHandling() {
            // Test implementation
        }
    }
}
```

### 2. Parameterized Tests

Test multiple inputs with single test method:

```kotlin
@ParameterizedTest
@ValueSource(strings = [
    "image/png",
    "image/jpeg",
    "font/woff2"
])
fun `valid matches`(mimeType: String) {
    val filter = mimeTypeFilterOf(mimeType)
    assertTrue { filter.matches(mimeType) }
}
```

### 3. Edge Case Organization

Dedicated nested class for edge cases:

```kotlin
@Nested
@DisplayName("Edge Cases")
inner class EdgeCases {
    @Test
    fun testWhitespaceOnlyText() { ... }

    @Test
    fun testBoundaryConditions() { ... }

    @Test
    fun testMalformedInput() { ... }

    @Test
    fun testUnicodeText() { ... }
}
```

### 4. Backtick Method Names (Kotlin Style)

```kotlin
@Test
fun `should serialize and deserialize ToneExample correctly`() {
    // More readable than testSerializeAndDeserializeToneExample
}
```

---

## Edge Cases Checklist

When writing tests, ensure coverage of these edge cases:

### Input Validation
- [ ] Empty string `""`
- [ ] Whitespace only `"   "`, `"\t"`, `"\n"`
- [ ] Null inputs (where applicable)
- [ ] Single character inputs

### Boundary Conditions
- [ ] Zero length
- [ ] Maximum length (e.g., 2000 characters for AI)
- [ ] Boundary -1, boundary, boundary +1

### Character Handling
- [ ] Unicode characters (Chinese, Arabic, Russian)
- [ ] Emojis (single and compound)
- [ ] Special characters (`@`, `$`, `&`, `<`, `>`)
- [ ] Escape sequences (`\n`, `\t`, `\\`)
- [ ] RTL/LTR mixed text

### Content Types
- [ ] HTML/XML content
- [ ] Code snippets
- [ ] URLs and email addresses
- [ ] Path separators (Windows `\` and Unix `/`)

### Error Conditions
- [ ] Network errors
- [ ] Resource exhaustion (memory, disk)
- [ ] Timeout scenarios
- [ ] Corrupted data

### Concurrency
- [ ] Rapid successive calls
- [ ] Callback integrity
- [ ] State consistency

---

## Test File Locations

```
app/
├── src/test/kotlin/                          # Unit tests
│   └── dev/patrickgold/florisboard/
│       ├── ime/
│       │   ├── ai/
│       │   │   ├── AiManagerTest.kt
│       │   │   └── TonePromptTest.kt
│       │   ├── smartbar/quickaction/
│       │   │   └── QuickActionArrangementTest.kt
│       │   └── text/
│       │       └── TextExtractionTest.kt
│       └── lib/
│           ├── kotlin/
│           │   └── StringsTest.kt
│           └── ext/
│               └── ExtensionAuthorTest.kt
└── src/androidTest/kotlin/                   # Instrumented tests
    └── dev/patrickgold/florisboard/
        ├── ExampleInstrumentedTest.kt
        └── FlorisImeServiceInstrumentedTest.kt

lib/
├── kotlin/src/test/kotlin/                   # lib:kotlin tests
│   └── org/florisboard/lib/kotlin/
│       └── MimeTypeFilterTest.kt
└── snygg/src/test/kotlin/                    # lib:snygg tests (11 files)
    └── org/florisboard/lib/snygg/
        ├── SnyggStylesheetTest.kt
        ├── SnyggStylesheetEditorTest.kt
        ├── SnyggRuleTest.kt
        ├── SnyggThemeTest.kt
        └── value/
            ├── SnyggShapeValueTest.kt
            ├── SnyggPaddingValueTest.kt
            ├── SnyggAppearanceValueTest.kt
            ├── SnyggUriValueTest.kt
            ├── SnyggSizeValueTest.kt
            ├── SnyggTextValueTest.kt
            └── SnyggFontValueTest.kt
```

---

## Adding New Tests

### 1. Create Test File

Place in appropriate directory under `src/test/kotlin/` (unit) or `src/androidTest/kotlin/` (instrumented).

### 2. Follow Naming Convention

```kotlin
// File: ComponentNameTest.kt
class ComponentNameTest {
    @Nested
    inner class FeatureName {
        @Test
        fun `should do something when condition`() { }
    }
}
```

### 3. Use DisplayName for Clarity

```kotlin
@Nested
@DisplayName("Feature Description")
inner class FeatureTests {
    @Test
    @DisplayName("Should do X when Y")
    fun testXWhenY() { }
}
```

### 4. Include Edge Cases

Always add a nested `EdgeCases` class testing boundaries and unusual inputs.

### 5. Run Tests Before Commit

```bash
./gradlew test
```

---

## Test Dependencies

The project uses these testing dependencies (from `gradle/libs.versions.toml`):

```toml
[libraries]
# Unit Testing
junit5 = "org.junit.jupiter:junit-jupiter:5.x.x"
kotlin-test = "org.jetbrains.kotlin:kotlin-test"

# Android Testing
androidx-test-ext = "androidx.test.ext:junit:x.x.x"
androidx-test-runner = "androidx.test:runner:x.x.x"
```

Add to module's `build.gradle.kts`:
```kotlin
dependencies {
    testImplementation(libs.junit5)
    testImplementation(libs.kotlin.test)
    androidTestImplementation(libs.androidx.test.ext)
    androidTestImplementation(libs.androidx.test.runner)
}
```
