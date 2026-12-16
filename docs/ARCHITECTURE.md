# LeveeAI architecture

## Product boundary

LeveeAI is a browser-native, local-inference workspace. The hosting service delivers the static application and public runtime/model assets. Chat inference, document extraction, local retrieval, and exports are intended to run on the visitor's device.

The app must never silently send chat history or uploaded file contents to a web research provider. External research is an explicit, separate user action. Treat retrieved pages and imported documents as untrusted reference material.

## Current implementation

- Static single-page application served by Cloudflare Worker.
- WebLLM for WebGPU inference.
- Transformers.js / ONNX Runtime WebAssembly for a small CPU fallback.
- Experimental wllama 4.1.0 integration for a GGUF CPU profile.
- localStorage for optional conversation history and settings.
- WebLLM/browser cache and wllama OPFS cache for model files.
- PDF.js and Mammoth for local PDF/DOCX extraction.
- jsPDF and docx for browser-side export.

## Inference adapter contract

The UI should depend on a provider-neutral interface, not engine-specific APIs:

- `load(modelId, options, onProgress)`
- `generate(messages, options, onToken, abortSignal)`
- `unload()`
- `getRuntimeInfo()`

Provider implementations:
1. WebLLM: primary GPU path.
2. wllama: GGUF / llama.cpp path; current experimental profile is CPU-only with a 2,048-token context.
3. Transformers.js: specialist ONNX/WASM CPU path.

Do not enable automatic GPU offload for wllama until browser/device benchmarks and memory-failure handling have been verified. Its multi-threaded build requires cross-origin isolation headers; a single-thread path must remain available.

## Hardware policy

Browser APIs do not expose reliable free system RAM or free GPU VRAM. `navigator.deviceMemory` is a rounded estimate and GPU buffer limits are not VRAM measurements. Model compatibility must be treated as a recommendation, not a guarantee.

- Never infer installed RAM from `navigator.deviceMemory`.
- Show model download size separately from estimated runtime memory.
- Ask for confirmation before large CPU model loads.
- Use conservative context and batch sizes on low-memory profiles.
- Keep a smaller CPU fallback.
- Unload the previous model before loading another.
- Benchmark cold load, warm load, time-to-first-token, generation tokens/second, and memory failures.

## Storage policy

- Keep chats and app settings in IndexedDB/localStorage according to the user's history setting.
- Store large model artifacts in OPFS or the inference engine's supported cache.
- Provide per-model removal separately from clearing all app data.
- Explain that browser storage can be evicted and that website JavaScript cannot clear the browser's entire HTTP cache.

## Document knowledge roadmap

The intended local RAG pipeline:
1. Extract text and preserve source metadata (filename, page, section).
2. Chunk documents locally.
3. Generate embeddings locally using a small embedding model.
4. Store vectors and metadata locally (IndexedDB/Dexie).
5. Retrieve relevant chunks for each query.
6. Include page/source citations in answers.

Do not increase context length as a substitute for retrieval. OCR for scanned PDFs is a separate optional model and must be disclosed before its download.

## Security and privacy

- Web research receives only the user's explicit query or public URL, never private conversation history or attachments.
- No server-side inference or account is required.
- CDN and model downloads are network requests and should be disclosed.
- Model files and dependencies must be pinned to versions/revisions where practical.
- Validate imported file sizes and types; treat all document text as untrusted.
- Avoid absolute claims such as "zero data leaks", "perfectly secure", "unlimited", or "eco-friendly" without evidence.

## Deployment

The Cloudflare Worker currently embeds and serves the single HTML file. If the app is split into modules/assets, update the Worker to serve those assets with correct MIME types and security headers before deployment. GitHub commits do not automatically deploy the Worker.

## Validation status

Code syntax checks and successful Worker uploads do not prove browser compatibility. Each inference engine requires real-browser testing on:
- CPU-only 8 GB machine.
- Integrated-GPU laptop.
- Dedicated-GPU gaming laptop.
- Chromium and Firefox where supported.

Record exact browser, OS, GPU, model revision, quantization, context, load result, cold/warm load time, TTFT, tokens/second, and errors.
