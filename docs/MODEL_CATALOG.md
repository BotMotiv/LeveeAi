# LeveeAI model catalogue

This is the initial hand-maintained catalogue. Model size is the download artifact size, not the full runtime memory requirement.

| Profile | Model | Format | Download | Context | Engine | Status |
|---|---|---|---:|---:|---|---|
| Lite CPU | Qwen2.5 0.5B Instruct | ONNX Q4 | ~786 MB (app estimate) | short prompt window | Transformers.js | Existing path |
| GGUF experimental | TinyLlama 1.1B Chat | Q4_K_M GGUF | 668,788,096 bytes (~669 MB decimal) | 2,048 | wllama 4.1.0 | Experimental integration |
| GPU | WebLLM prebuilt catalogue | Q4F16/Q4F32 variants | Varies | Model-dependent | WebLLM | Existing path |

## GGUF experimental entry

- Repository: https://huggingface.co/TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF
- File: `tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf`
- Declared model license tag: Apache-2.0 (verify model card and upstream terms before redistribution).
- Engine: https://github.com/ngxson/wllama
- Engine version: 4.1.0, MIT.
- Runtime: attempts default WebGPU layer offload when a compatible adapter is detected; retries with WebAssembly CPU (`n_gpu_layers: 0`) if GPU initialization fails. Uses `n_ctx: 2048` and a quantized Q8 KV cache.
- Cache: browser OPFS when available, managed by wllama.
- The current integration downloads the runtime from jsDelivr and the GGUF from Hugging Face. It is not a fully offline first visit.
- The GGUF profile is optional and not yet validated on real devices or all browsers.

## Model selection rules

1. Prefer a model that has been verified to load on the detected runtime.
2. Do not use browser memory estimates as hard compatibility guarantees.
3. Show download size, context, format, license and engine before download.
4. Avoid gated, non-commercial-only, or unclear-license models in the default catalogue.
5. Pin model revisions and verify file checksums before treating an artifact as production-stable.
