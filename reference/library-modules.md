# Library Modules Reference

This document provides a quick reference for all library modules in the project. These modules are stable utilities rarely modified during feature development.

## Module Overview

```mermaid
graph TD
    subgraph "Application Layer"
        APP[":app"]
    end

    subgraph "Library Layer"
        LA[":lib:android"]
        LK[":lib:kotlin"]
        LC[":lib:color"]
        LS[":lib:snygg"]
        LN[":lib:native"]
    end

    APP --> LA
    APP --> LS
    LA --> LK
    LC --> LK
    LS --> LA
    LS --> LC
    LS --> LK
```

## Module Details

### :lib:kotlin

| Property | Value |
|----------|-------|
| **Type** | JVM Library |
| **Purpose** | Pure Kotlin utilities with no Android dependencies |
| **Location** | `lib/kotlin/` |

#### Key Classes

| Class | Purpose |
|-------|---------|
| `FsFile` | File system abstraction |
| `GuardedByLock` | Thread-safe value wrapper |
| `MimeTypeFilter` | MIME type matching |
| `Flow.kt` | Kotlin Flow extensions |
| `Collections.kt` | Collection utilities |
| `Strings.kt` | String manipulation |
| `Result.kt` | Result type handling |

#### When to Use
- Need utilities that work in unit tests (no Android)
- File system operations
- Collection manipulation
- Coroutine/Flow utilities

---

### :lib:android

| Property | Value |
|----------|-------|
| **Type** | Android Library |
| **Purpose** | Android framework utilities and extensions |
| **Location** | `lib/android/` |
| **Depends On** | `:lib:kotlin` |

#### Key Classes

| Class | Purpose |
|-------|---------|
| `AndroidVersion` | Version checks (`ATLEAST_API28_P`, etc.) |
| `Context.kt` | Context extension functions |
| `Toast.kt` | Toast utilities (`showShortToast`, etc.) |
| `Vibrator.kt` | Haptic feedback |
| `PackageManager.kt` | Package info utilities |
| `ContentResolver.kt` | Content provider helpers |
| `UriSerializer` | Uri JSON serialization |

#### When to Use
- Android-specific utilities
- Version-safe API calls
- System service wrappers
- Context extensions

---

### :lib:color

| Property | Value |
|----------|-------|
| **Type** | Android Library |
| **Purpose** | Material 3 color scheme definitions |
| **Location** | `lib/color/` |
| **Depends On** | `:lib:kotlin`, `:lib:android` |

#### Key Classes

| Class | Purpose |
|-------|---------|
| `ColorPalette` | Enum of 35+ Material 3 colors |
| `*Scheme.kt` | Pre-defined color schemes |

#### Color Schemes Available
- FlorisDefaultKeyboardScheme
- FlorisDefaultSettingsScheme
- 20+ themed schemes (Blue, Red, Green, Purple, etc.)

#### When to Use
- Accessing Material 3 color definitions
- Creating new color schemes
- Theme development

---

### :lib:snygg

| Property | Value |
|----------|-------|
| **Type** | Android Library |
| **Purpose** | CSS-like styling system for keyboard UI |
| **Location** | `lib/snygg/` |
| **Depends On** | `:lib:kotlin`, `:lib:android`, `:lib:color` |

#### Key Classes

| Class | Purpose |
|-------|---------|
| `Snygg` | Specification of all style properties |
| `SnyggStylesheet` | Parsed stylesheet container |
| `SnyggRule` | Individual style rule |
| `SnyggPropertySet` | Property values for an element |
| `SnyggStylesheetEditor` | Runtime stylesheet modification |

#### Supported Properties

| Category | Properties |
|----------|------------|
| Colors | `background`, `foreground`, `borderColor` |
| Typography | `fontSize`, `fontFamily`, `fontWeight`, `fontStyle` |
| Layout | `padding`, `margin`, `borderWidth` |
| Shape | `shape` (rectangle, rounded, circle, cut) |
| Effects | `shadowElevation` |

#### Composable Components

| Component | Purpose |
|-----------|---------|
| `SnyggBox` | Styled container |
| `SnyggText` | Styled text |
| `SnyggButton` | Styled button |
| `SnyggRow` | Styled row |

#### When to Use
- Querying theme styles in Composables
- Building theme-aware UI
- Understanding the styling system

---

### :lib:native

| Property | Value |
|----------|-------|
| **Type** | Android Library with NDK |
| **Purpose** | JNI bindings for native (C/Rust) code |
| **Location** | `lib/native/` |
| **Depends On** | None |

#### Structure

```
lib/native/
├── src/main/
│   ├── kotlin/          # JNI declarations
│   ├── rust/            # Rust source code
│   │   ├── Cargo.toml
│   │   └── src/
│   └── cpp/             # CMake configuration
```

#### Build Process
1. CMake detects Rust toolchain
2. Cargo builds Rust to static library
3. CMake links with Android NDK
4. JNI bindings expose to Kotlin

#### When to Use
- Performance-critical operations
- Native algorithm implementations
- Currently minimal usage (reserved for future)

---

## Import Patterns

### From :lib:kotlin
```kotlin
import org.florisboard.lib.kotlin.collectIn
import org.florisboard.lib.kotlin.guardedByLock
import org.florisboard.lib.kotlin.io.FsFile
```

### From :lib:android
```kotlin
import org.florisboard.lib.android.showShortToast
import org.florisboard.lib.android.AndroidVersion
import org.florisboard.lib.android.systemService
```

### From :lib:snygg
```kotlin
import org.florisboard.lib.snygg.SnyggStylesheet
import org.florisboard.lib.snygg.ui.SnyggBox
import org.florisboard.lib.snygg.ui.rememberSnyggThemeQuery
```

---

## Adding to a New Module

To use these libraries in a new module, add to `build.gradle.kts`:

```kotlin
dependencies {
    implementation(project(":lib:kotlin"))
    implementation(project(":lib:android"))
    implementation(project(":lib:snygg"))
}
```
