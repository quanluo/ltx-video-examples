# LTX Video Examples

> **Independent platform notice:** Maintained by
> [LTX.dev](https://ltx.dev), an independent multi-model AI video platform.
> Not affiliated with or endorsed by Lightricks.

Reproducible LTX video-generation recipes for CLI, Python, local inference, and
production integration.

[Create AI videos on LTX.dev](https://ltx.dev) ·
[Official LTX-2 source](https://github.com/Lightricks/LTX-2) ·
[Practical documentation](https://github.com/quanluo/ltx-video-docs)

## Planned example catalog

| Example | Search intent | Verification status |
|---|---|---|
| `01-text-to-video-cli` | Run LTX text-to-video locally | Awaiting hardware test |
| `02-text-to-video-python` | LTX Python example | Awaiting hardware test |
| `03-image-to-video` | Animate an image with LTX | Awaiting hardware test |
| `04-audio-to-video` | Generate synchronized audio-video | Awaiting hardware test |
| `05-keyframe-interpolation` | Interpolate video keyframes | Awaiting hardware test |
| `06-low-vram-offload` | Run LTX with lower VRAM | Awaiting hardware test |
| `07-lora-training-minimal` | Train an LTX LoRA | Awaiting hardware test |

Unverified recipes are not published as working examples. See
[`examples/README.md`](examples/README.md) for the required recipe contract.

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
