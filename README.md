# GemmaBoard Knowledge Base

Welcome to the GemmaBoard (FlorisBoard fork) architecture knowledge base. This documentation helps developers, team leads, and AI assistants understand the codebase without analyzing each file.

## Quick Navigation

### Architecture
| Document | Description |
|----------|-------------|
| [Overview](architecture/overview.md) | System architecture, module graph, entry points |
| [Data Flows](architecture/data-flows.md) | Key data flows with Mermaid diagrams |
| [Design Decisions](architecture/design-decisions.md) | Why the architecture is designed this way |

### Components (Design Decision Points)
| Component | Description |
|-----------|-------------|
| [KeyboardManager](components/keyboard-manager.md) | Core input handling, layouts, key events |
| [NlpManager](components/nlp-manager.md) | Suggestion pipeline, provider architecture |
| [AiManager](components/ai-manager.md) | On-device LLM inference, model lifecycle |
| [FlorisImeService](components/floris-ime-service.md) | Main IME service, screen capture |
| [EditorInstance](components/editor-instance.md) | Text field connection, cursor/selection |
| [ThemeManager](components/theme-manager.md) | Theme loading, Snygg integration |

### Reference
| Document | Description |
|----------|-------------|
| [Library Modules](reference/library-modules.md) | lib:kotlin, lib:android, lib:color, lib:snygg, lib:native |
| [Test Coverage](reference/test-coverage.md) | Test files, coverage gaps, testing guidelines |

---

## Project Overview

**GemmaBoard** is an open-source Android keyboard (IME) with on-device AI capabilities.

### Key Features
- Full keyboard functionality (QWERTY, symbols, emoji)
- On-device AI suggestions using Gemma models
- Screen capture for contextual AI
- Extensive theming via Snygg
- Multiple language support

### Technology Stack
| Layer | Technology |
|-------|------------|
| UI | Jetpack Compose |
| State | StateFlow, LiveData |
| Async | Kotlin Coroutines |
| AI | MediaPipe GenAI SDK |
| Storage | Room Database |
| Theming | Snygg (custom CSS-like) |

---

## Architecture at a Glance

```mermaid
graph LR
    subgraph Entry
        FIS[FlorisImeService]
    end

    subgraph Core
        KM[KeyboardManager]
        NM[NlpManager]
        AM[AiManager]
        EI[EditorInstance]
        TM[ThemeManager]
    end

    subgraph UI
        TIL[TextInputLayout]
        SB[Smartbar]
    end

    FIS --> KM
    FIS --> EI
    FIS --> AM
    KM --> NM
    KM --> EI
    NM --> SB
    TM --> UI
```

---

## How to Use This Knowledge Base

### For Developers
1. Start with [Architecture Overview](architecture/overview.md)
2. Read [Design Decisions](architecture/design-decisions.md) to understand trade-offs
3. Dive into specific [Components](components/) as needed

### For Understanding a Feature
1. Check [Data Flows](architecture/data-flows.md) for the relevant flow
2. Read the component doc for implementation details
3. Follow integration points to related components

### For AI Assistants (Claude Code)
1. Reference this knowledge base before analyzing source files
2. Use Mermaid diagrams to understand relationships
3. Check component docs for extension points

---

## Key Files Quick Reference

| File | Purpose |
|------|---------|
| `FlorisApplication.kt` | App singleton, manager initialization |
| `FlorisImeService.kt` | Main IME service |
| `KeyboardManager.kt` | Input processing |
| `NlpManager.kt` | Suggestion pipeline |
| `AiManager.kt` | LLM inference |
| `EditorInstance.kt` | Text field connection |
| `ThemeManager.kt` | Theme management |

---

## Maintaining This Knowledge Base

### When to Update
| Change | Action |
|--------|--------|
| New component | Add component doc |
| Architecture change | Update overview and data-flows |
| New design decision | Add to design-decisions |
| Module structure change | Regenerate module graph |

### Regenerating Module Graph
```bash
./gradlew createModuleGraph
```

The graph will be inserted into [architecture/overview.md](architecture/overview.md).

---

## Contributing

When adding new features:
1. Update relevant component documentation
2. Add Mermaid diagrams for complex flows
3. Document design decisions and trade-offs
4. Keep this index updated
