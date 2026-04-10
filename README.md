# 🌟 Ethereal Image Maker

Transform any reference image or simple text description into a cinematic, high-fidelity still — automatically. No manual prompt engineering needed.

**By Rikin · [Comfy Compositing](https://www.youtube.com/@ComfyCompositing)**

---

## 📺 Video Guide

[![Ethereal Image Maker — The Part Of AI Images Nobody Talks About](https://img.youtube.com/vi/Wc4FIaleYtk/maxresdefault.jpg)](https://youtu.be/Wc4FIaleYtk?si=gQYs00TH7qXC9ve9)

👉 **[Watch on YouTube](https://youtu.be/Wc4FIaleYtk?si=gQYs00TH7qXC9ve9)**

---

## 🖼️ Sample Output

![Before vs After](EtherealImageMakerCompare.jpeg)

![Test Results 1](EtherealImageMakerTests1.jpeg)

![Test Results 2](EtherealImageMakerTests2.jpeg)

---

## How It Works

```
Input (Text Fields or Reference Image)
        ↓
Qwen3 VL — Prompt Enhancement
        ↓
Base Model + LoRAs — Generate
        ↓
Tiled Upscale + Final Refinement
        ↓
Output Image
```

You fill in simple fields (or drop a reference image), Qwen3 VL writes a dense cinematic prompt for you, and the model + LoRA stack does the rest.

---

## ⚠️ Before You Start

This is an **advanced workflow**. If you're new to ComfyUI, learn the basics first — how nodes connect, how samplers work, how LoRAs load. It will make a lot more sense once you have that foundation.

**Memory issues?** Two options:
- Swap to a GGUF quantized model
- Split the workflow into parts and run them separately — process one stage, save the output, load it into the next

**Red nodes?** Don't panic. Either install the missing nodes through ComfyUI Manager, or swap in a node you already have that does the same job.

---

## ⚙️ Models

Use any compatible checkpoint. The workflow was built around **Z-Image Turbo**:
- [Z-Image Turbo on Civitai](https://civitai.com/models/618322/z-image-turbo) — good starting point

> 💡 **Low VRAM?** Swap to a GGUF quantized model. Load via `UNETLoader` with a GGUF-compatible loader node installed.

The specific models used in the video are not public. Z-Image Turbo is the recommended starting point. Use the VAE that matches your base model.

---

## 🎨 LoRAs

Default stack used in the video:

| LoRA | Strength |
|---|---|
| [Midjourney Luneva Cinematic](https://civitai.com/models/2185167/midjourney-luneva-cinematic-lora) | 0.3 |
| [Luneva Cyber HD](https://civitai.com/models/2215818/luneva-cyber-hd-enhancer) | 0.5 |
| Z-Detail Slider | 0.5 |
| Z-Light Slider | 1.0 |

Swap these for any LoRAs from Civitai that match your target aesthetic. Just update the trigger word in the prompt to match.

---

## ✍️ Prompt Structure

Every prompt follows this order:

```
[LoRA trigger word]  →  [Qwen-enhanced scene]  →  [quality tags]
```

**The trigger word must come first** — it activates the LoRA before the model reads anything else.

### Two entry points:

**Text fields** — fill in shot, subject, environment, lighting, color, mood. Qwen expands it into a full cinematic paragraph automatically.

**Image upload** — drop any reference photo. Qwen reads it through vision and writes the prompt for you.

---

## 📐 Resolution

Use **Resolution Master** and select the preset for your base model.

Default: `ZImageTurbo → 3:4 Portrait` → **1296 × 1728**

Generating at the wrong resolution causes compositional distortion. The preset handles the math for you.

---

## 🔄 Sampling & Upscale

- **Two KSampler passes** — first establishes composition, second refines it
- **Tiled upscale** — splits into overlapping tiles, upscales each independently, reassembles
- **Final refinement pass** — denoise 0.5, 4 steps. Sharpens detail without changing the composition

---

## 🔧 Required Custom Nodes

Install all of these via ComfyUI Manager:

| Node | Purpose |
|---|---|
| [ComfyUI-EulerDiscreteScheduler](https://github.com/erosDiffusion/ComfyUI-EulerDiscreteScheduler) | Smooths Z-Image noise |
| [RES4LYF](https://github.com/ClownsharkBatwing/RES4LYF) | Advanced sampler |
| [ComfyUI Essentials](https://github.com/cubiq/ComfyUI_essentials) | CAS sharpener |
| [ComfyUI ControlNet Aux](https://github.com/Fannovel16/comfyui_controlnet_aux) | ControlNet preprocessors |
| [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) | Power Lora Loader, Fast Muter, etc. |
| [WAS Node Suite](https://github.com/ltdrdata/was-node-suite-comfyui) | Text, logic, image utils |
| [CRT-Nodes](https://github.com/PGCRT/CRT-Nodes) | Resolution Master |

---

## 🖼️ Models & Assets

| Asset | Notes |
|---|---|
| [Z-Image ControlNet](https://huggingface.co/alibaba-pai/Z-Image-Turbo-Fun-Controlnet-Union-2.0/tree/main) | Place in `models/model_patches` |
| [SCUNet Upscaler](https://github.com/cszn/KAIR/releases/download/v1.0/scunet_color_real_gan.pth) | Fast upscale model |

---

## 🎨 LUT Tools

- [Online LUT Maker](https://o-l-l-i.github.io/lut-maker/)
- [Fresh LUTs](https://freshluts.com/luts)

---

## 🙏 Credits

Original workflow idea: [Luneva Infinite Details Z-Image Workflow](https://civitai.com/models/2226355/luneva-infinite-details-z-image-workflow)

---

*Made by Rikin · Comfy Compositing*
