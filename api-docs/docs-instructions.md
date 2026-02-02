# Documentation Manual for Agents

This manual helps an agent locate exact info in api-docs/complete-docs.
Use it as a routing map, not as the source of truth.
All file paths are relative to api-docs/complete-docs.

## How to use this manual
1) Identify the task or question.
2) Jump to the matching topic or keyword section.
3) Open the specific file listed there.
4) Read the constraints and model caveats in that file.
5) Apply examples from that file only.

## Quick routing by intent
- "I need a quickstart and first call" -> inicio.md
- "I need a high level overview" -> visao-geral.md
- "Which SDK and how to install" -> libraries.md
- "Stateful or agentic interactions" -> interactions.md
- "Text generation and config" -> Recursos-principais/gerar-texto.md
- "Function calling flows" -> Recursos-principais/function-call.md
- "Structured JSON output" -> Recursos-principais/saida-estruturada.md
- "Thinking levels or budgets" -> Recursos-principais/thinking.md
- "Thought signature rules" -> Recursos-principais/thought-signatures.md
- "Audio understanding" -> Recursos-principais/audio-modal.md
- "Video understanding" -> Recursos-principais/video-modal.md
- "Image generation" -> modelos/gemini-3.md (image sections)
- "Model catalog and capabilities" -> modelos/gemini.md
- "File upload and lifecycle" -> guias/api-files.md
- "How to send files in requests" -> guias/entrada-arquivos.md
- "Media resolution tuning" -> guias/media-resolution.md
- "Token counting and limits" -> guias/tokens-count.md
- "Code execution tool" -> ferramentas-agentes/code-execution.md

## Capability to doc table (fast lookup)
| Capability or task | Primary doc | Supporting docs |
| --- | --- | --- |
| First request / setup | inicio.md | libraries.md |
| Model selection | modelos/gemini.md | modelos/gemini-3.md |
| Interactions API | interactions.md | Recursos-principais/function-call.md |
| Text generation | Recursos-principais/gerar-texto.md | Recursos-principais/thinking.md |
| Structured JSON output | Recursos-principais/saida-estruturada.md | Recursos-principais/function-call.md |
| Function calling | Recursos-principais/function-call.md | Recursos-principais/thought-signatures.md |
| Thinking controls | Recursos-principais/thinking.md | Recursos-principais/thought-signatures.md |
| Thought signature rules | Recursos-principais/thought-signatures.md | Recursos-principais/function-call.md |
| File input methods | guias/entrada-arquivos.md | guias/api-files.md |
| Files API operations | guias/api-files.md | guias/entrada-arquivos.md |
| Token counting | guias/tokens-count.md | guias/media-resolution.md |
| Media resolution tuning | guias/media-resolution.md | guias/tokens-count.md |
| Audio understanding | Recursos-principais/audio-modal.md | guias/entrada-arquivos.md |
| Video understanding | Recursos-principais/video-modal.md | guias/entrada-arquivos.md |
| Image generation | modelos/gemini-3.md | ferramentas-agentes/code-execution.md |
| Code execution tool | ferramentas-agentes/code-execution.md | Recursos-principais/function-call.md |

## File map (grouped)
### Root overviews
- inicio.md: quickstart, install, first request examples.
- visao-geral.md: overview of models, capabilities, and entry links.
- libraries.md: official SDKs, install, legacy migration.
- interactions.md: Interactions API beta, stateful flows, tools.

### Recursos principais (core capabilities)
- Recursos-principais/gerar-texto.md: text generation and config.
- Recursos-principais/saida-estruturada.md: JSON schema output.
- Recursos-principais/function-call.md: tool calling design.
- Recursos-principais/thinking.md: thinking levels, summaries, cost.
- Recursos-principais/thought-signatures.md: signature rules.
- Recursos-principais/audio-modal.md: audio analysis.
- Recursos-principais/video-modal.md: video analysis.

### Guias (how-to)
- guias/entrada-arquivos.md: input methods comparison.
- guias/api-files.md: Files API operations and limits.
- guias/media-resolution.md: media token budget tuning.
- guias/tokens-count.md: token counting and context windows.

### Modelos
- modelos/gemini.md: model catalog and capability matrix.
- modelos/gemini-3.md: Gemini 3 features and migration.

### Ferramentas e agentes
- ferramentas-agentes/code-execution.md: Python code execution tool.

## Model selection and versioning
- Use modelos/gemini.md to pick a model by capability and limits.
- Preview models change often; check update dates and cutoffs.
- "latest" aliases can move; prefer explicit version strings.
- Gemini 3 models use thinking_level, not thinking_budget.
- Gemini 2.5 models use thinking_budget; some cannot disable thinking.

## Interactions API (beta) guidance
- All Interactions details are in interactions.md.
- Interactions are stored by default; retention is 55 days paid, 1 day free.
- store=false disables background and previous_interaction_id.
- generation_config, tools, system_instruction are per interaction.
- Background mode is agent-only.
- Some tool combinations are not supported in beta.

## Function calling and tool use
- function-call.md is the primary guide.
- Define function schemas clearly and keep tool sets small.
- Function calling modes: AUTO, ANY, NONE, VALIDATED (preview).
- Parallel calls must keep result order when returning tool results.
- Use thought signatures in Gemini 3 function calling or you will get 400 errors.
- For OpenAI compatibility, signatures live under tool_calls.extra_content.google.

## Thought signatures and thinking
- thought-signatures.md defines the exact preservation rules.
- Always return signatures in the same part; do not merge parts.
- Sequential tool steps must preserve all signatures across steps.
- Streaming may place signatures in an empty text chunk.
- Dummy signatures are only for special migration cases.

## Structured output (JSON)
- saida-estruturada.md describes JSON schema support.
- Use response_mime_type = application/json and response_json_schema.
- Only a subset of JSON Schema is supported; avoid deep nesting.
- Gemini 2.0 needs explicit propertyOrdering.
- Structured output can combine with tools on Gemini 3 preview.

## Text generation configuration
- gerar-texto.md documents generation_config and system_instruction.
- For Gemini 3, keep temperature at 1.0 to avoid loops.
- Streaming uses generateContentStream or streamGenerateContent.
- Chat helpers are SDK-only; REST uses generateContent with history.

## Files and media inputs
- entrada-arquivos.md compares inline, Files API, GCS, and URLs.
- api-files.md is the operational guide for upload, list, delete.
- Inline size limits: 100 MB per request, PDFs 50 MB.
- Files API limits: 2 GB per file, 20 GB per project, 48 hours storage.
- External URLs can be rejected for safety or unsupported MIME types.

## Media resolution tuning
- media-resolution.md is the authority for media_resolution.
- Per-part media_resolution is Gemini 3 only and v1alpha.
- LOW and MEDIUM for video can be identical in Gemini 3.
- Use HIGH for text heavy video or image detail.

## Token counting and context
- tokens-count.md explains tokenization and count APIs.
- Token rates: video ~263 tokens/sec, audio ~32 tokens/sec.
- System instructions and tools count toward input tokens.

## Audio understanding
- audio-modal.md covers formats, limits, and transcripts.
- Inline audio limit is 20 MB total request size.
- Audio is downsampled and multi-channel is merged.
- For real-time, use Live API (not in this doc set).

## Video understanding
- video-modal.md covers File API, inline, and YouTube URLs.
- Use File API for long or large videos.
- YouTube URLs are preview and may have tier limits.
- Video is sampled at 1 FPS for visual description.

## Image generation and image tools
- gemini-3.md covers image generation and image editing.
- Code execution with images is in code-execution.md.
- Image generation requires thought signatures for Gemini 3.

## Code execution tool
- code-execution.md is the authoritative guide.
- Python only; no custom libraries; 30s runtime limit.
- Outputs can include plots as inline images.
- Enabled via tool config; parse executableCode and codeExecutionResult parts.

## Common pitfalls and fixes
- Missing thought signatures in Gemini 3 function calls -> 400 error.
- Using thinking_budget with thinking_level in Gemini 3 -> 400 error.
- Using external URLs on Gemini 2.0 -> not supported.
- Lowering temperature on Gemini 3 -> looping or degraded output.
- Returning tool results out of order in parallel calling -> validation errors.
- Ignoring file ACTIVE state after upload -> request failures.

## Suggested keyword search map
- "interaction", "store", "previous_interaction_id" -> interactions.md
- "function_call", "functionResponse" -> Recursos-principais/function-call.md
- "thought_signature", "signature" -> Recursos-principais/thought-signatures.md
- "thinking_level", "thinkingBudget" -> Recursos-principais/thinking.md
- "response_json_schema", "structured output" -> Recursos-principais/saida-estruturada.md
- "media_resolution" -> guias/media-resolution.md
- "count_tokens", "usage_metadata" -> guias/tokens-count.md
- "Files API", "file_uri" -> guias/api-files.md and guias/entrada-arquivos.md
- "audio", "transcription" -> Recursos-principais/audio-modal.md
- "video", "YouTube" -> Recursos-principais/video-modal.md
- "image generation", "nano banana" -> modelos/gemini-3.md
- "model list", "capabilities" -> modelos/gemini.md

## Maintenance notes
- Update this manual when models or limits change.
- Prefer the latest official SDKs listed in libraries.md.
- Mark preview or beta features explicitly in downstream docs.
- Keep examples aligned with current model names.
