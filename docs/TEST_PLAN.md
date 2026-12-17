# LeveeAI validation plan

Do not mark an inference engine production-ready based only on syntax checks or a successful deployment.

## Browser and device matrix

| Device class | Required tests |
|---|---|
| 8 GB RAM, Core i3, no discrete GPU | Transformers.js CPU; wllama GGUF CPU fallback; model unload; tab stability |
| 8–16 GB RAM, integrated GPU | WebGPU adapter, smallest WebLLM model, CPU fallback |
| Gaming laptop with discrete GPU | WebLLM model sizes, adapter selection, VRAM pressure, unload/reload |
| High-memory desktop | Larger WebLLM models; wllama WebGPU offload and CPU fallback |
| Chromium | All primary workflows |
| Firefox | WebGPU and WebAssembly compatibility; wllama fallback behavior |

## GGUF / wllama acceptance criteria

- Runtime module loads from the pinned CDN version.
- WASM binary loads from the matching pinned release.
- Hugging Face GGUF download completes and resumes after an interrupted download.
- Model is cached in OPFS where supported.
- 2,048-token context is applied.
- A compatible WebGPU adapter triggers default GPU layer offload; failed GPU initialization retries CPU mode with `n_gpu_layers: 0`.
- A short prompt generates a valid chat completion.
- Streaming updates the chat UI without freezing it.
- Stop aborts generation and preserves partial output.
- Unload releases workers and model memory.
- Reload reuses the local cache.
- Clear session and model cache removes the wllama-managed model cache.
- Model loading failures show the exact error and leave the previous app state usable.

## Performance measurements

For each model/device combination, record:
- Browser version and operating system.
- CPU, GPU model and installed RAM (recorded by the tester, not inferred from browser APIs).
- Model repository, exact file, revision and quantization.
- Download size and cold-load time.
- Warm-load time.
- Time to first token.
- Generation tokens per second over at least 100 generated tokens.
- Peak memory if measurable using OS tools.
- Whether the browser tab crashed, became unresponsive or swapped heavily.

## Release gates

1. No syntax errors.
2. Worker deployment succeeds.
3. Live app loads in Chromium.
4. Existing WebLLM and Transformers.js paths still work.
5. wllama runtime and model load on at least one CPU-only device.
6. Streaming, abort, unload, cache reuse and clear-cache all pass.
7. Privacy review confirms no chat history or attachments are sent to the research relay.
8. README accurately describes any untested or unsupported behavior.