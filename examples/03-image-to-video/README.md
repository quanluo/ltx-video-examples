# LTX-2.3 Image-to-Video CLI Example

Status: source-reviewed against LTX-2 commit `9377758`; not independently run.

The official distilled CLI accepts one or more `--image` arguments in the form:

```text
--image PATH FRAME_INDEX STRENGTH [CRF]
```

This example conditions the first frame on `assets/reference.jpg`.

## Prepare an input

Place an image you own or are permitted to use at:

```text
assets/reference.jpg
```

Do not commit private faces, customer media, or copyrighted material without
the appropriate rights.

## Generate

Complete the model downloads and installation from the
[text-to-video example](../01-text-to-video-cli/README.md), then run:

```bash
uv run python -m ltx_pipelines.distilled \
  --distilled-checkpoint-path models/ltx-2.3/ltx-2.3-22b-distilled-1.1.safetensors \
  --spatial-upsampler-path models/ltx-2.3/ltx-2.3-spatial-upscaler-x2-1.1.safetensors \
  --gemma-root models/gemma-3-12b \
  --image assets/reference.jpg 0 0.8 \
  --seed 21 \
  --prompt "The camera slowly pushes toward the subject while a light breeze moves loose fabric and nearby leaves. Natural shadows shift across the scene, background depth remains coherent, and soft environmental ambience accompanies the motion." \
  --output-path output/image-to-video.mp4
```

`0` targets the first frame and `0.8` is the conditioning strength in this
example. Treat the value as a starting point, not a universal optimum.

## Expected result

An MP4 is written to `output/image-to-video.mp4`. Image adherence and motion
depend on the input, prompt, checkpoint, conditioning strength, and current
pipeline implementation.

## Sources

- [Official conditioning documentation](https://github.com/Lightricks/LTX-2/blob/main/packages/ltx-pipelines/docs/conditioning.md)
- [Official CLI argument source](https://github.com/Lightricks/LTX-2/blob/main/packages/ltx-pipelines/src/ltx_pipelines/utils/args.py)
- [Official distilled pipeline](https://github.com/Lightricks/LTX-2/blob/main/packages/ltx-pipelines/src/ltx_pipelines/distilled.py)
