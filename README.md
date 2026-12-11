# LeveeAI

**Your AI. Your Device. Your Rules.**

LeveeAI is a local-first AI workspace. The language model runs in the visitor's browser using WebGPU through [MLC WebLLM](https://github.com/mlc-ai/web-llm). Cloud hosting serves the website and public model assets; it does not perform chat inference.

## Current application

- Browser-local model catalogue with WebGPU acceleration when compatible and a CPU/WebAssembly fallback through Transformers.js.
- Streaming local chat with browser-stored conversation history (optional), a Stop control for interruptible generation, and model unload support.
- Optional, user-triggered web research with Offline, Ask-first, and Available-on-click modes. The permission choice lasts for the current browser session. Only the query/public-page retrieval is sent to a third-party text extraction relay; private chat history and attached files are not sent with it.
- Local text, Markdown, CSV, JSON, PDF and DOCX extraction (PDF/DOCX libraries are loaded when needed).
- Browser-side PDF, DOCX and TXT conversation export.
- Offline mode, session-scoped internet permission, clearable local history, WebGPU adapter diagnostics that distinguish buffer limits from GPU memory, automatic CPU fallback when WebGPU is unavailable or initialization fails, device diagnostics for browser-reported RAM/CPU threads, high-performance-preference WebGPU adapter details, API buffer limits, storage and WebAssembly/WebGL support; explicit CPU-memory warnings/confirmation, reduced CPU thread use when cross-origin isolation is unavailable, shorter CPU prompts and generation limits, remembered model selection, responsive interface and reduced-motion support.
- Local document intake has a 20 MB per-file limit; PDF text extraction is capped at 80 pages and extracted context at 35,000 characters. Scanned-PDF OCR is not yet implemented.
- Lightweight Three.js neural-orb visual, animated ambient background, responsive layout and reduced-motion support; core controls remain accessible without WebGL.

## Live preview

- Live application: https://leveeai.owstechgenius.workers.dev/

The live application is served by a Cloudflare Worker. New GitHub commits do not automatically update the Worker; the Worker must be redeployed after code changes. Current live URL: https://leveeai.owstechgenius.workers.dev/ Full real-device inference testing is still required.

## Run it

This is a static browser application. Serve the repository root over HTTP (for example, with any static file server) or deploy it to Cloudflare Pages. Open the app in a modern browser. WebGPU is used when a compatible adapter/model is available; otherwise Automatic mode uses Transformers.js with ONNX Runtime WebAssembly on the CPU. CPU mode is more broadly compatible but slower, and model downloads still require an internet connection on first use.

No Ollama, Python, local inference server, API key, or account is required. The CPU fallback currently offers Qwen2.5 0.5B Instruct in 4-bit ONNX form (approximately 786 MB of model weights, plus tokenizer/runtime files). CPU loading always requires an explicit risk confirmation. The browser's `navigator.deviceMemory` value is a rounded, privacy-limited estimate: it is not a measurement of installed RAM or free RAM, and a reported 4 GB does not prove an 8 GB laptop has only 4 GB installed. WebGPU does not reliably expose free GPU VRAM; adapter buffer limits are not VRAM measurements. These diagnostics are guidance, not a guarantee that a model will fit or that a tab cannot crash. Larger models require more memory and may be impractically slow on CPU. Actual availability and performance depend on browser support, system RAM, CPU speed, storage, and (for GPU mode) graphics hardware.

## Privacy boundaries

- Chat inference runs in the browser. Conversation history is stored in browser localStorage when enabled. When disabled, previously saved session history is not loaded and the stored history is cleared when the setting is saved.
- File extraction and document export run in the browser. Files are not uploaded by these features.
- The website and JavaScript dependencies are downloaded from hosting/CDN providers.
- When the user explicitly triggers web research, the search query is sent to the configured public web-reading relay. Retrieved public page text is then passed into the local model. Never include private chat history or file contents in a web request.
- Browser extensions, device compromise, browser sync, shared computers, and external dependencies are outside this app's control. Do not promise absolute security or zero data exposure.

## Model and dependency licensing

WebLLM, model weights, fonts and browser libraries have their own licenses and terms. Review the exact selected model's license and all third-party dependency terms before commercial distribution. The model catalogue is provided by WebLLM and may change.

## Deployment

Cloudflare Pages can host this static app. A deployment is not complete until the Pages project and a successful production deployment are visible in the Cloudflare account.
