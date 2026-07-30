# LTX-2.3 Text-to-Video with FP8 and CPU Offload

Status: source-reviewed against LTX-2 commit `9377758`; not independently run.

This variation uses two official common CLI options:

- `--quantization fp8-cast` downcasts a BF16 checkpoint during inference;
- `--offload cpu` keeps transformer weights in system memory and streams them
  to the GPU.

Both options trade resources and may reduce speed. No minimum-memory claim is
made here.

## Command

Complete the downloads and installation from the
[text-to-video example](../01-text-to-video-cli/README.md), then run:

```bash
uv run python -m ltx_pipelines.distilled \
  --distilled-checkpoint-path models/ltx-2.3/ltx-2.3-22b-distilled-1.1.safetensors \
  --spatial-upsampler-path models/ltx-2.3/ltx-2.3-spatial-upscaler-x2-1.1.safetensors \
  --gemma-root models/gemma-3-12b \
  --quantization fp8-cast \
  --offload cpu \
  --max-batch-size 1 \
  --seed 7 \
  --prompt "A macro shot follows a small brass clockwork bird as it unfolds its wings on a wooden workbench. Tiny gears turn with crisp metallic clicks. Warm window light moves across engraved feathers while the camera makes a slow clockwise orbit." \
  --output-path output/low-vram-text-to-video.mp4
```

## Operational notes

- CPU offload requires sufficient system RAM and transfers weights during
  inference.
- Disk offload is also exposed by the upstream CLI, but is expected to be
  slower because weights are streamed from storage.
- `fp8-scaled-mm` is a different path intended for FP8 checkpoints and hardware
  with native FP8 support; do not substitute it blindly.
- Use `--help` on the checked-out pipeline version before running.

## Sources

- [Official installation and common flags](https://github.com/Lightricks/LTX-2/blob/main/packages/ltx-pipelines/docs/installation.md)
- [Official optimization guide](https://github.com/Lightricks/LTX-2/blob/main/packages/ltx-pipelines/docs/optimization.md)
- [CLI argument source](https://github.com/Lightricks/LTX-2/blob/main/packages/ltx-pipelines/src/ltx_pipelines/utils/args.py)
