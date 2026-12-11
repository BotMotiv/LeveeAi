# LeveeAI

**Your AI. Your Device. Your Rules.**

LeveeAI is a local-first AI workspace. The language model runs in the visitor's browser using WebGPU through [MLC WebLLM](https://github.com/mlc-ai/web-llm). Cloud hosting serves the website and public model assets; it does not perform chat inference.

## Current application

- Browser-local model catalogue and WebGPU model loading.
- Streaming local chat with browser-stored conversation history (optional), a Stop control for interruptible generation, and model unload support.
- Optional, user-triggered web research with Offline, Ask-first, and Available-on-click modes. The permission choice lasts for the current browser session. Only the query/public-page retrieval is sent to a third-party text extraction relay; private chat history and attached files are not sent with it.
- Local text, Markdown, CSV, JSON, PDF and DOCX extraction (PDF/DOCX libraries are loaded when needed).
- Browser-side PDF, DOCX and TXT conversation export.
- Offline mode, session-scoped internet permission, clearable local history, WebGPU adapter diagnostics that distinguish buffer limits from GPU memory, remembered model selection, responsive interface and reduced-motion support.
- Local document intake has a 20 MB per-file limit; PDF text extraction is capped at 80 pages and extracted context at 35,000 characters. Scanned-PDF OCR is not yet implemented.
- Lightweight Three.js neural-orb visual, animated ambient background, responsive layout and reduced-motion support; core controls remain accessible without WebGL.

## Live preview

- Production project: https://leveeai.pages.dev
- Current immutable deployment: https://c93483fc.leveeai.pages.dev

The current deployment was uploaded directly to Cloudflare Pages and includes privacy-focused response headers. JavaScript syntax has been checked, but full real-device WebGPU inference and browser interaction testing are still outstanding. Git-based automatic deployments are not connected yet because the Cloudflare Pages Git integration returned an internal installation error. New commits to GitHub therefore do not automatically update the live site until a deployment pipeline is connected.

## Run it

This is a static browser application. Serve the repository root over HTTP (for example, with any static file server) or deploy it to Cloudflare Pages. Open `index.html` in a modern browser with WebGPU support (current Chrome/Edge desktop recommended).

No Ollama, Python, local inference server, API key, or account is required. The initial model download can be several GB; the chosen model is cached by the browser when supported. Actual model availability and performance depend on the browser, GPU, memory, and WebGPU implementation.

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
