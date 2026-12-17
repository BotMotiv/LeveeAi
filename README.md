# LeveeAI

**Your AI. Your Device. Your Rules.**

LeveeAI is a local-first AI workspace. Language-model inference runs in the visitor's browser; cloud hosting serves the website, JavaScript runtimes, and public model assets, not chat inference. The app currently has three inference paths: WebGPU through [MLC WebLLM](https://github.com/mlc-ai/web-llm), a small CPU fallback through [Transformers.js](https://github.com/huggingface/transformers.js), and an experimental GGUF path through [wllama](https://github.com/ngxson/wllama), a browser binding for llama.cpp.

## Current application

- Browser-local model catalogue with WebGPU acceleration through WebLLM, CPU/WebAssembly fallback through Transformers.js, and an experimental GGUF/llama.cpp engine through wllama 4.1.0.
- Experimental GGUF profile: TinyLlama 1.1B Chat Q4_K_M (668,788,096 bytes, approximately 638 MiB / 669 MB decimal), loaded with a 2,048-token context. It attempts wllama's default WebGPU layer offload when a compatible adapter is detected, then retries with CPU-only inference (`n_gpu_layers: 0`) if GPU initialization fails. wllama caches model files in browser-managed OPFS where supported. The model is served from Hugging Face; the wllama JavaScript and WASM runtime are fetched from jsDelivr. This profile is opt-in and is not yet validated across browsers or devices.
- Streaming local chat with browser-stored conversation history (optional), a Stop control for interruptible generation, and model unload support.
- Optional, user-triggered web research with Offline, Ask-first, and Available-on-click modes. The permission choice lasts for the current browser session. Only the query/public-page retrieval is sent to a third-party text extraction relay; private chat history and attached files are not sent with it.
- Local text, Markdown, CSV, JSON, PDF and DOCX extraction (PDF/DOCX libraries are loaded when needed).
- Browser-side PDF, DOCX and TXT conversation export.
- A full site-data reset that unloads active inference, clears Cache API/local databases and the wllama-managed GGUF model cache (OPFS where supported), then reloads the app. Browser-managed HTTP cache is not directly cleared.
- Offline mode, session-scoped internet permission, clearable local history, WebGPU adapter diagnostics that distinguish buffer limits from GPU memory, automatic CPU fallback when WebGPU is unavailable or initialization fails, device diagnostics for browser-reported RAM/CPU threads, high-performance-preference WebGPU adapter details, API buffer limits, storage and WebAssembly/WebGL support; explicit CPU-memory warnings/confirmation, reduced CPU thread use when cross-origin isolation is unavailable, shorter CPU prompts and generation limits, remembered model selection, responsive interface and reduced-motion support.
- Local document intake has a 20 MB per-file limit; PDF text extraction is capped at 80 pages and extracted context at 35,000 characters. Scanned-PDF OCR is not yet implemented.
- Lightweight Three.js neural-orb visual, animated ambient background, responsive layout and reduced-motion support; core controls remain accessible without WebGL.

## Live preview

- Live application: https://leveeai.owstechgenius.workers.dev/

The live application is served by a Cloudflare Worker. New GitHub commits do not automatically update the Worker; the Worker must be redeployed after code changes. Current live URL: https://leveeai.owstechgenius.workers.dev/ Full real-device inference testing is still required.

## Run it

This is a static browser application. Serve the repository root over HTTP (for example, with any static file server) or deploy it to Cloudflare Pages. Open the app in a modern browser. Automatic mode uses WebLLM when a compatible WebGPU model is available; otherwise it uses Transformers.js with ONNX Runtime WebAssembly on the CPU. The separate GGUF profile tries wllama/llama.cpp WebGPU offload first when a compatible adapter is detected, then falls back to CPU. The first download of the app's runtime and model files requires internet access; previously cached model files may be reused when the browser preserves its storage.

No Ollama, Python, local inference server, API key, or account is required. CPU choices are Qwen2.5 0.5B Instruct in 4-bit ONNX form (approximately 786 MB of model weights, plus tokenizer/runtime files) and the experimental TinyLlama 1.1B Q4_K_M GGUF (approximately 669 MB). Both require an explicit memory-risk confirmation. The GGUF integration now attempts WebGPU offload, but GPU operation and speed still require real device testing. The browser's `navigator.deviceMemory` value is a rounded, privacy-limited estimate: it is not a measurement of installed RAM or free RAM, and a reported 4 GB does not prove an 8 GB laptop has only 4 GB installed. WebGPU does not reliably expose free GPU VRAM; adapter buffer limits are not VRAM measurements. These diagnostics are guidance, not a guarantee that a model will fit or that a tab cannot crash. Larger models require more memory and may be impractically slow on CPU. Actual availability and performance depend on browser support, system RAM, CPU speed, storage, and (for GPU mode) graphics hardware.

## Privacy boundaries

- Chat inference runs in the browser. Conversation history is stored in browser localStorage when enabled. When disabled, previously saved session history is not loaded and the stored history is cleared when the setting is saved.
- File extraction and document export run in the browser. Files are not uploaded by these features.
- The website and JavaScript dependencies are downloaded from hosting/CDN providers.
- When the user explicitly triggers web research, the search query is sent to the configured public web-reading relay. Retrieved public page text is then passed into the local model. Never include private chat history or file contents in a web request.
- Browser extensions, device compromise, browser sync, shared computers, and external dependencies are outside this app's control. Do not promise absolute security or zero data exposure.

## Model and dependency licensing

WebLLM, wllama (MIT), Transformers.js, model weights, fonts and browser libraries have their own licenses and terms. The selected TinyLlama GGUF repository declares Apache-2.0; model and quantization provenance should still be checked before commercial redistribution. Review every exact model license and all third-party dependency terms before commercial distribution. The WebLLM model catalogue is provided by WebLLM and may change.

## Deployment

Cloudflare Pages can host this static app. A deployment is not complete until the Pages project and a successful production deployment are visible in the Cloudflare account.
