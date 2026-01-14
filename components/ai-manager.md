# AiManager

**Location**: `app/src/main/kotlin/dev/patrickgold/florisboard/ime/ai/AiManager.kt`

## Purpose

AiManager handles on-device LLM inference using MediaPipe GenAI SDK. It manages model lifecycle, processes screenshots and text for AI-powered suggestions, and provides tone-based text rewriting.

## Key Responsibilities

- Initialize and manage LLM model lifecycle
- Load model allowlist configuration
- Process screenshots with multimodal inference
- Generate text rewrites with configurable tones
- Manage LLM inference sessions

## Class Diagram

```mermaid
classDiagram
    class AiManager {
        <<Manager>>
        -context: Context
        -allowlist: AiModelAllowlist
        -selectedModel: AiModel
        -llmInference: LlmInference
        -llmSession: LlmInferenceSession
        -promptsManager: PromptsManager
        +initialize()
        +generateResponse(bitmap, promptId, onResult, onError)
        +generateTextResponse(text, tone, onResult, onError)
        +getAvailableTones(): List~String~
        -initializeLlmInference()
        -loadAllowlist()
        -processScreenshotWithPrompt()
    }

    class AiModel {
        <<data class>>
        +name: String
        +modelFile: String
        +llmSupportImage: Boolean
        +defaultConfig: ModelConfig
        +downloadUrl: String?
    }

    class AiModelAllowlist {
        <<data class>>
        +models: List~AiModel~
    }

    class PromptsManager {
        +getPrompt(id: String): String
        +getPromptForTone(tone: String, text: String): String
        +getAvailableTones(): List~String~
    }

    class LlmInference {
        <<MediaPipe>>
        +createFromOptions(): LlmInference
    }

    class LlmInferenceSession {
        <<MediaPipe>>
        +addQueryChunk(text: String)
        +addImage(image: MPImage)
        +generateResponseAsync(callback)
    }

    AiManager --> AiModelAllowlist : loads
    AiManager --> AiModel : uses
    AiManager --> PromptsManager : uses
    AiManager --> LlmInference : creates
    AiManager --> LlmInferenceSession : manages
    AiModelAllowlist --> AiModel : contains
```

## State Machine

```mermaid
stateDiagram-v2
    [*] --> Uninitialized

    Uninitialized --> LoadingAllowlist: initialize()
    LoadingAllowlist --> SelectingModel: allowlist loaded
    SelectingModel --> ModelNotFound: no suitable model
    SelectingModel --> CheckingFile: model selected

    CheckingFile --> ModelNotFound: file doesn't exist
    CheckingFile --> InitializingLLM: file exists

    InitializingLLM --> Ready: LlmInference created
    InitializingLLM --> Error: exception thrown

    Ready --> Processing: generateResponse()
    Processing --> Ready: response complete
    Processing --> Error: inference error

    ModelNotFound --> [*]
    Error --> [*]

    note right of Ready
        Can process multiple
        requests sequentially
    end note
```

## Sequence Diagram: Screenshot Processing

```mermaid
sequenceDiagram
    participant FIS as FlorisImeService
    participant AM as AiManager
    participant PM as PromptsManager
    participant LLM as LlmInferenceSession
    participant ASP as AiSuggestionProvider

    FIS->>AM: generateResponse(bitmap, promptId)

    alt Model not ready
        AM-->>FIS: onError("Model not loaded")
    else Model ready
        AM->>PM: getPrompt(promptId)
        PM-->>AM: prompt string

        AM->>LLM: addQueryChunk(prompt)
        AM->>AM: BitmapImageBuilder(bitmap).build()
        AM->>LLM: addImage(mpImage)
        AM->>LLM: generateResponseAsync(callback)

        loop Streaming response
            LLM-->>AM: partialResult, done=false
            AM->>AM: fullResponse.append(partialResult)
        end

        LLM-->>AM: "", done=true
        AM->>AM: cleanResponse()
        AM-->>FIS: onResult(response)
        FIS->>ASP: setSuggestion(response)
    end
```

## Sequence Diagram: Text Rewriting

```mermaid
sequenceDiagram
    participant FIS as FlorisImeService
    participant AM as AiManager
    participant PM as PromptsManager
    participant LLM as LlmInferenceSession

    FIS->>AM: generateTextResponse(text, tone)
    AM->>PM: getPromptForTone(tone, text)
    PM-->>AM: formatted prompt

    AM->>LLM: addQueryChunk(prompt)
    AM->>LLM: generateResponseAsync()

    LLM-->>AM: streaming response
    AM-->>FIS: onResult(rewrittenText)
```

## Supported Models

| Model | Size | Vision | Default |
|-------|------|--------|---------|
| Gemma-3n-E2B-it-int4 | 3.1GB | Yes | Yes |
| Gemma-3n-E4B-it-int4 | 4.4GB | Yes | No |
| Gemma3-1B-IT q4 | 554MB | No | No |
| Qwen2.5-1.5B-Instruct | 1.6GB | No | No |

## Configuration

### Model Allowlist
Located at `assets/ai_model_allowlist.json`:
```json
{
  "models": [
    {
      "name": "Gemma 3n E2B",
      "modelFile": "gemma-3n-E2B-it-int4.task",
      "llmSupportImage": true,
      "defaultConfig": {
        "maxTokens": 4096
      }
    }
  ]
}
```

### Prompts Configuration
Managed by `PromptsManager`:
- Default prompts for screen context
- Tone-based prompts for text rewriting
- Extensible prompt system

## Extension Points

### Adding a New Tone

1. Update `PromptsManager.getPromptForTone()`:
```kotlin
"my-tone" -> "Rewrite in my-tone style: $text"
```

2. Register in `getAvailableTones()`:
```kotlin
return listOf(..., "my-tone")
```

### Adding a New Model

1. Add to `ai_model_allowlist.json`
2. Push model file to device
3. Model will be auto-detected on next initialize()

## Integration Points

| Component | Interaction |
|-----------|-------------|
| `FlorisImeService` | Triggers AI generation |
| `ScreenCaptureManager` | Provides screenshots |
| `AiSuggestionProvider` | Receives AI results |
| `PromptsManager` | Provides prompt templates |

## Design Rationale

### Why On-Device Inference?
- **Privacy**: Keyboard input never leaves device
- **Offline**: Works without internet
- **Latency**: No network round-trip

### Callback Pattern for Async Results
```kotlin
fun generateResponse(
    bitmap: Bitmap,
    promptId: String,
    onResult: (String) -> Unit,
    onError: (String) -> Unit
)
```
- Streaming responses need callbacks
- Caller controls what happens with result
- Error handling at call site

### Session Reuse
- `LlmInferenceSession` is created once
- Reused for multiple queries
- Reduces initialization overhead

## Thread Safety

- All inference runs on coroutine worker threads
- Callbacks may not be on main thread
- UI operations must dispatch to main thread:
```kotlin
// In FlorisImeService
withContext(Dispatchers.Main) {
    aiSuggestionProvider.setSuggestion(response)
}
```
