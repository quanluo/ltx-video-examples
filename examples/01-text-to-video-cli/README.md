# LTX-2.3 Text-to-Video CLI Example

Status: source-reviewed against LTX-2 commit `9377758`; not independently run.

This recipe uses the official `DistilledPipeline`, which the upstream pipeline
selection guide describes as the fastest inference path using predefined
sigmas. It produces an MP4 with jointly generated video and audio.

## Prerequisites

- Linux environment with a compatible NVIDIA/CUDA setup
- Git and `uv`
- accepted access to the gated LTX-2.3 and Gemma model repositories
- local storage for the model, text encoder, upscaler, and output

Review the [LTX-2 Community License](https://github.com/Lightricks/LTX-2/blob/main/LICENSE)
before downloading or using the model.

## Install

```bash
git clone https://github.com/Lightricks/LTX-2.git
cd LTX-2
uv sync --frozen
```

Download the files named in the current upstream README:

```bash
hf auth login
hf download Lightricks/LTX-2.3 \
  ltx-2.3-22b-distilled-1.1.safetensors \
  ltx-2.3-spatial-upscaler-x2-1.1.safetensors \
  --local-dir models/ltx-2.3
hf download google/gemma-3-12b-it-qat-q4_0-unquantized \
  --local-dir models/gemma-3-12b
```

## Generate

```bash
uv run python -m ltx_pipelines.distilled \
  --distilled-checkpoint-path models/ltx-2.3/ltx-2.3-22b-distilled-1.1.safetensors \
  --spatial-upsampler-path models/ltx-2.3/ltx-2.3-spatial-upscaler-x2-1.1.safetensors \
  --gemma-root models/gemma-3-12b \
  --seed 42 \
  --prompt "A quiet train crosses a steel bridge at blue hour. The camera tracks beside the front carriage while cool mist drifts above the river. Wheels click rhythmically on the rails, wind passes the microphone, and a distant station bell rings once." \
  --output-path output/text-to-video.mp4
```

The command shape and flag names come from the official pipeline CLI. Run
`uv run python -m ltx_pipelines.distilled --help` against your checked-out
version before execution because defaults can change between releases.

## Expected result

An MP4 is written to `output/text-to-video.mp4`. The exact composition, audio,
duration, resolution, runtime, and memory use depend on the installed revision,
checkpoint, defaults, and hardware. This repository does not claim measured
values.

## Sources

- [Official LTX-2 README](https://github.com/Lightricks/LTX-2)
- [Official installation and CLI flags](https://github.com/Lightricks/LTX-2/blob/main/packages/ltx-pipelines/docs/installation.md)
- [Distilled pipeline source](https://github.com/Lightricks/LTX-2/blob/main/packages/ltx-pipelines/src/ltx_pipelines/distilled.py)
