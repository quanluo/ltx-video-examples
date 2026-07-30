# LTX Video Examples

> **Independent platform notice:** Maintained by
> [LTX.dev](https://ltx.dev), an independent multi-model AI video platform.
> Not affiliated with or endorsed by Lightricks.

Reproducible LTX video-generation recipes for CLI, Python, local inference, and
production integration.

[Create AI videos on LTX.dev](https://ltx.dev) ·
[Official LTX-2 source](https://github.com/Lightricks/LTX-2) ·
[Practical documentation](https://github.com/quanluo/ltx-video-docs)

## Start with the independent guides

- [Install LTX-2.3 locally](https://github.com/quanluo/ltx-video-docs/blob/main/docs/getting-started/install-ltx-video-locally.md)
  → [LTX.dev creation workspace](https://ltx.dev/studio/text-to-video)
- [Understand GPU and VRAM requirements](https://github.com/quanluo/ltx-video-docs/blob/main/docs/hardware/ltx-video-gpu-requirements.md)
  → [LTX.dev creation workspace](https://ltx.dev/studio/text-to-video)
- Return to the [LTX.dev ecosystem hub](https://github.com/quanluo/ltx-dev-ecosystem)
  for workflows, prompts, and model comparisons.

## Planned example catalog

| Example | Search intent | Verification status |
|---|---|---|
| [`01-text-to-video-cli`](examples/01-text-to-video-cli/README.md) | Run LTX text-to-video locally | Source-reviewed |
| [`02-low-vram-text-to-video`](examples/02-low-vram-text-to-video/README.md) | Use FP8 and CPU offload | Source-reviewed |
| [`03-image-to-video`](examples/03-image-to-video/README.md) | Animate an image with LTX | Source-reviewed |
| `04-audio-to-video` | Generate synchronized audio-video | Awaiting hardware test |
| `05-keyframe-interpolation` | Interpolate video keyframes | Awaiting hardware test |
| `06-low-vram-offload` | Run LTX with lower VRAM | Awaiting hardware test |
| `07-lora-training-minimal` | Train an LTX LoRA | Awaiting hardware test |

These recipes were checked against LTX-2 source commit
[`9377758`](https://github.com/Lightricks/LTX-2/commit/9377758131b1ffde4b7f766804590a6617bf2ab9).
They were not independently executed by LTX.dev, so no runtime or VRAM result is
claimed. See [`examples/README.md`](examples/README.md) for the recipe contract.

## Reproducibility standard

Every released example must state:

- LTX model and code version;
- exact dependencies and command;
- checkpoint and pipeline;
- hardware, VRAM, precision, resolution, frames, and seed;
- observed runtime, clearly separated from estimates;
- expected output and rights/provenance;
- common failure modes;
- last-tested date.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Never commit model weights, access
tokens, private inputs, or media you do not have permission to redistribute.

## License

Original repository content is available under the [MIT License](LICENSE).
Models and dependencies retain their own licenses.
Tested LTX video generation examples for CLI, Python, and production integration.
