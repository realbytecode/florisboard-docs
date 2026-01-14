# Knowledge Base Setup & Maintenance Instructions

Instructions for Claude Code to automatically set up and maintain an Android/Kotlin project knowledge base.

---

## Directory Structure

Create this structure in the project:

```
/docs/knowledge-base/
├── overview/
│   └── architecture-summary.md
├── modules/
│   ├── <module-name>/
│   │   ├── class-diagram.mermaid
│   │   └── README.md
│   └── ...
```

Module dependency graph goes directly in the project's root README.md.

---

## Part 1: Module Dependencies

### Setup

Add to root `build.gradle.kts`:

```kotlin
plugins {
    id("dev.iurysouza.modulegraph") version "0.13.0"
}

moduleGraphConfig {
    readmePath.set("${rootDir}/README.md")
    heading.set("### Module Graph")
    theme.set(Theme.NEUTRAL)
    setStyleByModuleType.set(true)
}
```

### Generate

```bash
./gradlew createModuleGraph
```

---

## Part 2: Class Diagrams

### Setup

Download `urm-core.jar` from Maven Central and place in `tools/` directory:
https://repo1.maven.org/maven2/com/iluwatar/urm/urm-core/

### Generate

First build the project:
```bash
./gradlew assembleDebug
```

Then generate class diagrams:
```bash
java -cp "app/build/intermediates/javac/debug/classes:tools/urm-core.jar" \
  com.iluwatar.urm.DomainMapperCli \
  -p <package.name> \
  -s mermaid \
  -f docs/knowledge-base/modules/<module-name>/class-diagram.mermaid
```

Options:
- `-p` — Package to scan
- `-s` — Output format: `mermaid`
- `-f` — Output file path

### Helper Script

Create `scripts/generate-class-diagrams.sh`:

```bash
#!/bin/bash
URM_JAR="tools/urm-core.jar"
CLASSES="app/build/intermediates/javac/debug/classes"
OUTPUT_DIR="docs/knowledge-base/modules"

# Populate with project's packages
packages=()

for pkg in "${packages[@]}"; do
  module_name="${pkg##*.}"
  mkdir -p "$OUTPUT_DIR/$module_name"
  java -cp "$CLASSES:$URM_JAR" com.iluwatar.urm.DomainMapperCli \
    -p "$pkg" -s mermaid -f "$OUTPUT_DIR/$module_name/class-diagram.mermaid"
  echo "Generated: $module_name"
done
```

---

## Part 3: AI Synthesis

### Architecture Summary

After generating the module graph, create `docs/knowledge-base/overview/architecture-summary.md` containing:

1. Purpose of each module
2. Architectural pattern used (MVVM, Clean Architecture, MVI, etc.)
3. Key integration points between modules
4. Data flow overview

Base this on the Mermaid graph in README.md.

### Module READMEs

For each module, create `docs/knowledge-base/modules/<module>/README.md` containing:

1. Module purpose (one sentence)
2. Key classes and their responsibilities
3. Public API / how other modules interact with this module
4. Dependencies (what this module requires)

Base this on the class diagram for that module.

---

## Maintenance Triggers

### When to regenerate module graph:

- New module added
- Module deleted
- Module dependencies changed (implementation/api changes in build.gradle)

Run:
```bash
./gradlew createModuleGraph
```

### When to regenerate class diagrams:

- New class added to a module
- Class deleted from a module
- Class renamed
- Significant changes to class relationships (inheritance, composition)

Run:
```bash
./gradlew assembleDebug
./scripts/generate-class-diagrams.sh
```

Or for a single module:
```bash
java -cp "app/build/intermediates/javac/debug/classes:tools/urm-core.jar" \
  com.iluwatar.urm.DomainMapperCli \
  -p <changed.package> -s mermaid \
  -f docs/knowledge-base/modules/<module>/class-diagram.mermaid
```

### When to update module README:

- After regenerating that module's class diagram
- When module's purpose or public API changes
- When key classes are added/removed/renamed

**Update the corresponding `docs/knowledge-base/modules/<module>/README.md` to reflect changes.**

### When to update architecture summary:

- After regenerating module graph
- When architectural patterns change
- When new integration points are added

**Update `docs/knowledge-base/overview/architecture-summary.md` to reflect changes.**

---

## Initial Setup Checklist

1. Add module-graph plugin to `build.gradle.kts`
2. Run `./gradlew createModuleGraph`
3. Download `urm-core.jar` to `tools/`
4. Create `scripts/generate-class-diagrams.sh` with project packages
5. Run `./gradlew assembleDebug`
6. Run `./scripts/generate-class-diagrams.sh`
7. Generate `docs/knowledge-base/overview/architecture-summary.md`
8. Generate README.md for each module in `docs/knowledge-base/modules/`
9. Commit all to repository

---

## Memory Reminders

**IMPORTANT: When making changes to any module, remember to:**

1. If module structure changed → regenerate class diagram for that module
2. If class diagram regenerated → update that module's README.md
3. If module dependencies changed → regenerate module graph
4. If module graph regenerated → update architecture-summary.md

Keep documentation in sync with code changes.
