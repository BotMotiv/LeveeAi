# LeveeAI

LeveeAI is a browser-first AI workspace. Its core language model runs on the visitor's device using WebGPU; it does not require Ollama, Python, a local server, or a hosted inference API.

## Goals

- Zero-install experience: open the website and use the built-in tools.
- Browser-local LLM inference with capability detection and model selection.
- Browser-side PDF and DOCX creation and document reading.
- Optional online web research.
- Optional local image generation when browser hardware and model support make it practical.

## Deployment

The frontend is designed for static hosting such as GitHub Pages. Large model weights should be hosted separately from this repository and cached by the browser after the visitor chooses a model.

## Important limitations

The first visit may require downloading several gigabytes of model data. WebGPU support and available memory vary by device. Image generation requires a separate image model and is not included merely by adding the chat model.

This repository is under active development; features should be described as available only after they are implemented and tested.
