## Download Z-Image Turbo Quantized Weights

Source:
[https://huggingface.co/leejet/Z-Image-Turbo-GGUF/tree/main](https://huggingface.co/leejet/Z-Image-Turbo-GGUF/tree/main)
Recommended for 4GB VRAM:

* **Q4_0** or **Q3_K**
* Q2_K is also available (but lower quality)

## Download Quantized Qwen3-4B Weights

Source:
[https://huggingface.co/unsloth/Qwen3-4B-Instruct-2507-GGUF/tree/main](https://huggingface.co/unsloth/Qwen3-4B-Instruct-2507-GGUF/tree/main)
Compatible options for 4GB VRAM:

* **Q4_K_M (recommended: excellent performance/size balance)**
* Q6_K / Q5_K_M, etc.

## Download VAE

[https://huggingface.co/black-forest-labs/FLUX.1-schnell/tree/main](https://huggingface.co/black-forest-labs/FLUX.1-schnell/tree/main)

You may use:

* The original VAE
* Flux.1 VAE
  ✔ They are essentially identical

---

## Example Command

```
.\bin\Release\sd-cli.exe --diffusion-model  z_image_turbo-Q3_K.gguf --vae ae.safetensors  --llm Qwen3-4B-Instruct-2507-Q4_K_M.gguf -p "A cinematic, melancholic photograph of a solitary hooded figure walking through a sprawling, rain-slicked metropolis at night. The city lights are a chaotic blur of neon orange and cool blue, reflecting on the wet asphalt. The scene evokes a sense of being a single component in a vast machine. Superimposed over the image in a sleek, modern, slightly glitched font is the philosophical quote: 'THE CITY IS A CIRCUIT BOARD, AND I AM A BROKEN TRANSISTOR.' -- moody, atmospheric, profound, dark academic" --cfg-scale 1.0 -v --offload-to-cpu --diffusion-fa -H 1024 -W 512
```

---

### Recommended Flags for Low VRAM

| Flag               | Description                                                                                           |
| ------------------ | ----------------------------------------------------------------------------------------------------- |
| `--offload-to-cpu` | Loads weights into VRAM only during computation → significantly reduces VRAM usage with no speed loss |
| `--diffusion-fa`   | Enables Flash Attention → faster and more memory-efficient                                            |

---

### Optional Optimizations (Useful for Large Resolution)

| Flag                | Function                                                     |
| ------------------- | ------------------------------------------------------------ |
| `--vae-conv-direct` | Reduces VRAM usage during VAE decoding                       |
| `--vae-tiling`      | Applies tiled VAE processing → much lower memory consumption |
| `--clip-on-cpu`     | Allows you to run Qwen-3 4B on the CPU, enabling you to work with models of higher precision |

More command-line parameters can be found at [https://github.com/leejet/stable-diffusion.cpp/tree/master/examples/cli](https://github.com/leejet/stable-diffusion.cpp/tree/master/examples/cli).

---

### Comparison of Different Quantization Types

| bf16 | q8_0 | q6_K | q5_0 | q4_K | q4_0 | q3_K | q2_K|
|---|---|---|---|---|---|---|---|
| <img width="256" alt="bf16" src="https://github.com/user-attachments/assets/a9bf237b-039f-4cd3-a2df-0531d89cefce" /> | <img width="256" alt="q8_0" src="https://github.com/user-attachments/assets/639707c0-8045-4ccc-8b5a-575a74684859" /> | <img width="256" alt="q6_K" src="https://github.com/user-attachments/assets/f303cd97-2d95-4a71-bf5a-3b9861e1145b" /> | <img width="256" alt="q5_0" src="https://github.com/user-attachments/assets/c5531bcb-e94a-4cba-8eed-d25b8b55523a" />  | <img width="256" alt="q4_K" src="https://github.com/user-attachments/assets/0670cf1a-284e-49a6-81da-b2ad31ad3149" /> | <img width="256" alt="q4_0" src="https://github.com/user-attachments/assets/14252981-1b77-4eab-a556-6d9d399b5c53" /> | <img width="256" alt="q3_K" src="https://github.com/user-attachments/assets/dff6433b-a47a-491f-8fae-993cc82468c8" /> | <img width="256" alt="q2_K" src="https://github.com/user-attachments/assets/b3195ed4-6bfa-4935-9d87-f01861239f8c" /> |
