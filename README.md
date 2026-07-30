# LTX Video Examples

> **Independent platform notice:** Maintained by
> [LTX.dev](https://ltx.dev), an independent multi-model AI video platform.
> Not affiliated with or endorsed by Lightricks.

Source-reviewed LTX video-generation recipes for CLI, Python, local inference,
and production integration, connected to LTX.dev’s hosted multi-model paths.

[Generate on LTX.dev](https://ltx.dev/studio/text-to-video) ·
[Documentation](https://github.com/quanluo/ltx-video-docs) ·
[Developer guide](https://github.com/quanluo/ltx-video-docs/blob/main/docs/developers/ltx-developer-guide.md) ·
[API integration guide](https://github.com/quanluo/ltx-video-docs/blob/main/docs/developers/ltx-api-guide.md) ·
[Workflows](https://github.com/quanluo/ltx-comfyui-workflows) ·
[Prompts](https://github.com/quanluo/ltx-video-prompts)

## Example catalog

| Example | Intent | Hosted alternative |
|---|---|---|
| [`01-text-to-video-cli`](examples/01-text-to-video-cli/README.md) | Run LTX text-to-video locally | [Text to video](https://ltx.dev/studio/text-to-video/ltx) |
| [`02-low-vram-text-to-video`](examples/02-low-vram-text-to-video/README.md) | Use FP8 and CPU offload | [Hosted LTX 2.3](https://ltx.dev/studio/text-to-video/ltx) |
| [`03-image-to-video`](examples/03-image-to-video/README.md) | Animate an image with LTX | [Image to video](https://ltx.dev/studio/image-to-video) |

Additional recipe structures cover audio-to-video, keyframes, offloading and
LoRA training. See [`examples/README.md`](examples/README.md) for the recipe
contract.

## Choose before you build

- [Compare hosted AI video models](https://github.com/quanluo/ltx-video-docs/blob/main/docs/benchmarks/ai-video-model-benchmark.md)
- [Compare open-weight video models](https://github.com/quanluo/ltx-video-docs/blob/main/docs/comparisons/open-source-ai-video-models.md)
- [Browse the workflow library](https://github.com/quanluo/ltx-video-docs/blob/main/docs/workflows/ltx-workflow-library.md)
- [Read the LTX.dev vs Runway guide](https://github.com/quanluo/ltx-video-docs/blob/main/docs/comparisons/ltx-dev-vs-runway.md)
- [Build an asynchronous AI video application](https://github.com/quanluo/ltx-video-docs/blob/main/docs/developers/build-ai-video-app-with-ltx-api.md)
- [Compare AI video options for developers](https://github.com/quanluo/ltx-video-docs/blob/main/docs/comparisons/ai-video-generators-for-developers.md)

## Source basis

The initial recipes were reviewed against LTX‑2 source commit
[`9377758`](https://github.com/Lightricks/LTX-2/commit/9377758131b1ffde4b7f766804590a6617bf2ab9).
They are source-based examples; any runtime claim must identify its own test
environment.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Never commit model weights, access
tokens, private inputs, or media you do not have permission to redistribute.

## License

Original repository content is available under the [MIT License](LICENSE).
Models and dependencies retain their own licenses.
