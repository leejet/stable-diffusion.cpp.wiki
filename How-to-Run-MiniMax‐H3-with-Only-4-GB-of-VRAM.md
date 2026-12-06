# How to Run MiniMax-H3 with Only 4 GB of VRAM

With automatic memory management, `stable-diffusion.cpp` can run MiniMax-H3 on a 4 GB GPU. The examples below use **864 × 480 and 124 frames with audio**, which gives you about five seconds at 24 fps. Higher resolutions and longer clips are also possible, depending on your GPU and settings. Use a recent CUDA, HIP, or Vulkan build for your GPU.

## Get stable-diffusion.cpp

Choose either option below.

- **Download a prebuilt release** for your operating system and GPU backend. [GitHub Releases](https://github.com/leejet/stable-diffusion.cpp/releases)
- **Build from source** using the project’s instructions. [Build guide](https://github.com/leejet/stable-diffusion.cpp/blob/master/docs/build.md)

## Download the weights

Start with the **pruned FL2VA INT8 ConvRot** checkpoint for faster inference. The four files below take about **52 GB of disk space**. [INT8 ConvRot support](https://github.com/leejet/stable-diffusion.cpp/blob/master/docs/guides/int8_convrot.md#backend-support)

| Component | File | Folder |
| --- | --- | --- |
| Diffusion model | [minimax_h3_fl2va_pruned_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/main/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors) | `models/diffusion_models/` |
| Text encoder | [qwen3vl_32b_minimax_h3_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/main/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors) | `models/text_encoders/` |
| Video VAE | [minimax_h3_video_vae_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/main/vae/minimax_h3_video_vae_int8_convrot.safetensors) | `models/vae/` |
| Audio VAE | [minimax_h3_audio_vae_fp32.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/main/vae/minimax_h3_audio_vae_fp32.safetensors) | `models/vae/` |

If disk space is tight, try the pruned FL2VA Q4_K_M GGUF checkpoint. [MiniMax-H3 GGUF downloads](https://huggingface.co/leejet/MiniMax-H3-GGUF/tree/main)

## Run in the Web UI

From your checkout or extracted release folder, start the Web UI with the bundled launcher.

**Windows (PowerShell)**

```powershell
.\start-server.bat
```

**Linux/macOS**

```sh
sh ./start-server.sh
```

1. Open [the local Web UI](http://127.0.0.1:1234/) and click **Model**.
2. Select **MiniMax H3 FL2VA** and assign the four files to their matching slots.
3. Enter a prompt, set the resolution to **864 × 480** and the video length to **124 frames**, then click **Generate**. [Web UI guide](https://github.com/leejet/stable-diffusion.cpp/blob/master/examples/server/README.md#web-ui)

## Run from the command line

```sh
sd-cli -M vid_gen \
  --diffusion-model models/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors \
  --llm models/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors \
  --vae models/vae/minimax_h3_video_vae_int8_convrot.safetensors \
  --audio-vae models/vae/minimax_h3_audio_vae_fp32.safetensors \
  --sampling-method euler --cfg-scale 1 \
  -W 864 -H 480 --video-frames 124 --fps 24 \
  -p "A small sailboat crosses a quiet lake at sunrise. Gentle waves and birdsong." \
  -o h3.avi
```

## Performance tips

`sd.cpp` manages weight placement and selects Flash Attention automatically by default. If generation feels slow, try **640 × 352 at 56 frames** first. Fewer pixels and frames make it quicker to test prompts. [Performance guide](https://github.com/leejet/stable-diffusion.cpp/blob/master/docs/guides/performance.md)

On a supported CUDA build and GPU, you can also try `--sage-attn`. [SageAttention requirements and usage](https://github.com/leejet/stable-diffusion.cpp/blob/master/docs/guides/sage_attention.md)

For first/last-frame conditioning, reference inputs, upscaling, pi-H3, and HyperFlow H3 Flash, see the [MiniMax-H3 model guide](https://github.com/leejet/stable-diffusion.cpp/blob/master/docs/models/minimax_h3.md).
