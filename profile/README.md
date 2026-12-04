<div align="center">

<img src="https://raw.githubusercontent.com/Ordryth/imagica-releases/main/assets/logo.png" alt="Imagica" width="96" />

# Ordryth

**Private, on-device AI tools for creative work.**

We make **Imagica Desktop**, an AI image studio that runs 100+ open models on your own computer.<br/>
No cloud, no queues, no technical setup. Your prompts and images never leave your device.

<br/>

<a href="https://imagica.co.in/desktop"><img src="https://img.shields.io/badge/⬇%20%20Download%20Imagica%20Desktop-22C55E?style=for-the-badge" alt="Download Imagica Desktop" height="42" /></a>

<br/><br/>

[![Latest release](https://img.shields.io/github/v/release/Ordryth/imagica-releases?style=flat-square&color=6E56CF&label=latest)](https://imagica.co.in/desktop)
[![Downloads](https://img.shields.io/github/downloads/Ordryth/imagica-releases/total?style=flat-square&color=22C55E)](https://imagica.co.in/desktop)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-0EA5E9?style=flat-square)](#download-and-install)
[![Models](https://img.shields.io/badge/models-100%2B-F59E0B?style=flat-square)](#model-library)

[Website](https://imagica.co.in) &nbsp;·&nbsp;
[Models](https://imagica.co.in/models) &nbsp;·&nbsp;
[FAQ](https://imagica.co.in/faq) &nbsp;·&nbsp;
[Imagica Desktop](https://imagica.co.in/desktop) &nbsp;·&nbsp;
[Privacy](https://imagica.co.in/privacy) &nbsp;·&nbsp;
[Support](https://imagica.co.in/support) &nbsp;·&nbsp;
[Discord](https://discord.gg/xBducrKaPV) &nbsp;·&nbsp;
[LinkedIn](https://www.linkedin.com/company/imagicastudio/)

<br/>

<img src="https://raw.githubusercontent.com/Ordryth/imagica-releases/main/assets/showcase/A93Q0PPHR616HEVPWEW35SXJG0.webp" height="150" />
<img src="https://raw.githubusercontent.com/Ordryth/imagica-releases/main/assets/showcase/XHP4F49BF3TC0M0163V4F0GGB0.webp" height="150" />
<img src="https://raw.githubusercontent.com/Ordryth/imagica-releases/main/assets/showcase/ASMP4Q8E78TCGCG51N1A2Z2HK0.webp" height="150" />
<img src="https://raw.githubusercontent.com/Ordryth/imagica-releases/main/assets/showcase/64390NZJ71D9T8ZG7SM44C8HZ0.webp" height="150" />
<img src="https://raw.githubusercontent.com/Ordryth/imagica-releases/main/assets/showcase/1YRE7MVJA8Z7H93PZNPK61DE80.webp" height="150" />

<sub>Images created with Imagica Desktop on consumer hardware.</sub>

</div>

---

<details>
<summary><b>Contents</b></summary>

- [About Ordryth](#about-ordryth)
- [Imagica Desktop](#imagica-desktop)
- [Screenshots](#screenshots)
- [Features](#features)
- [Model library](#model-library)
- [Node workflows](#node-workflows)
- [Roadmap](#roadmap)
- [Download and install](#download-and-install)
- [System requirements](#system-requirements)
- [Privacy and security](#privacy-and-security)
- [Technology](#technology)
- [Release history](#release-history)
- [FAQ](#faq)
- [Community and support](#community-and-support)

</details>

## About Ordryth

Ordryth is a software company based in India. We build **Imagica**, a family of creative tools that run modern AI models directly on the user's own computer.

Generative AI is mostly sold as a cloud service: every image is uploaded, billed and queued on someone else's servers. The open alternatives run locally, but expect users to install Python, wire up node graphs and research the right settings for every model. We believe creative work should stay with the people who make it, and that it shouldn't take an engineer to do it.

<table>
<tr>
<td width="25%" valign="top"><b>Private</b><br/><sub>Everything runs on your device. No account is needed to create.</sub></td>
<td width="25%" valign="top"><b>Simple</b><br/><sub>No Python, no command line. Imagica sets up its AI engine for your hardware.</sub></td>
<td width="25%" valign="top"><b>Accurate</b><br/><sub>Every model runs with the settings its developers recommend.</sub></td>
<td width="25%" valign="top"><b>Offline</b><br/><sub>Once a model is downloaded, no internet is needed and there are no per-image costs.</sub></td>
</tr>
</table>

### At a glance

| | |
| :--- | :--- |
| **Product** | Imagica Desktop, an AI image studio |
| **Platforms** | Windows · macOS (Apple Silicon) · Linux |
| **Model library** | 100+ curated open models |
| **Hardware** | NVIDIA (CUDA) · Apple Silicon (Metal) · AMD on Linux (ROCm) · CPU |
| **Releases** | 25 since October 2026, with automatic updates |
| **Quality** | About 2,000 automated tests |

## Imagica Desktop

A complete AI image studio for **Windows, macOS and Linux**: create images from text, edit and restore photos, and enlarge them to 4K, all in one app.

1. **Install** Imagica. It detects your graphics hardware and installs a matching AI engine.
2. **Choose a model.** *Best for your computer* lists the ones that run well on yours.
3. **Describe your image** and generate 1, 2 or 4 at a time.
4. **Edit, refine and upscale** without leaving the app.

## Screenshots

<table>
<tr>
<td width="50%" valign="top">
<b>Studio</b><br/><sub>Choose a model, describe the image, generate.</sub><br/><br/>
<a href="https://imagica.co.in/desktop"><img src="https://raw.githubusercontent.com/Ordryth-Org/.github/main/profile/assets/studio.png" alt="The Imagica Studio" /></a>
</td>
<td width="50%" valign="top">
<b>Model library</b><br/><sub>100+ models, sorted by what suits your computer.</sub><br/><br/>
<a href="https://imagica.co.in/desktop"><img src="https://raw.githubusercontent.com/Ordryth-Org/.github/main/profile/assets/models.png" alt="Imagica's model library" /></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<b>Node workflows</b><br/><sub>Every step of an image, open to change.</sub><br/><br/>
<a href="https://imagica.co.in/desktop"><img src="https://raw.githubusercontent.com/Ordryth-Org/.github/main/profile/assets/node-editor.png" alt="Imagica's node editor making an image of a red fox" /></a>
</td>
<td width="50%" valign="top">
<b>Workspaces</b><br/><sub>Separate environments for different projects.</sub><br/><br/>
<a href="https://imagica.co.in/desktop"><img src="https://raw.githubusercontent.com/Ordryth-Org/.github/main/profile/assets/home.png" alt="Imagica's workspaces screen" /></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<b>Image to Image</b><br/><sub>Start from a photo and transform it.</sub><br/><br/>
<a href="https://imagica.co.in/desktop"><img src="https://raw.githubusercontent.com/Ordryth-Org/.github/main/profile/assets/node-editor-image-to-image.png" alt="An Image to Image workflow" /></a>
</td>
<td width="50%" valign="top">
<b>Preferences</b><br/><sub>Choose where models and images are stored.</sub><br/><br/>
<a href="https://imagica.co.in/desktop"><img src="https://raw.githubusercontent.com/Ordryth-Org/.github/main/profile/assets/preferences.png" alt="Imagica's storage preferences" /></a>
</td>
</tr>
</table>

<div align="center">

<a href="https://imagica.co.in/desktop"><img src="https://img.shields.io/badge/View%20more%20on%20imagica.co.in-6E56CF?style=for-the-badge" alt="View more on imagica.co.in" height="34" /></a>
&nbsp;
<a href="https://imagica.co.in/desktop"><img src="https://img.shields.io/badge/⬇%20%20Download%20Imagica%20Desktop-22C55E?style=for-the-badge" alt="Download Imagica Desktop" height="34" /></a>

</div>

## Features

### Create

| | |
| :--- | :--- |
| **Text to image** | FLUX, Stable Diffusion XL and 1.5, SD 3.5, Qwen-Image, Z-Image, Krea, Ideogram, Kolors and more. |
| **Model recipes** | Each model runs with its developer's sampler, steps, guidance, VAE and prompt tags. All of them can be viewed and changed. |
| **Imagica Exact** | Turns automatic prompt additions off, for exactly the prompt you typed. |
| **Quality boost** | Generates at each model's native size, then adds a detail pass for sharper shapes and faces. |
| **Prompt assistant** | A small on-device AI adds setting, camera, lighting and mood, or the right tags for anime models, and translates prompts into English. |
| **Styles and LoRAs** | Style presets, plus LoRAs from your own files or Civitai. |
| **Sizes** | 1:1, 16:9, 9:16, 4:3, 3:2, 21:9 and more, with HD and 4K upscaling. |

### Edit

| | |
| :--- | :--- |
| **Change an image** | Paste or drag in any image and describe the change. |
| **Inpainting** | Paint over an area and describe what should be there. The rest of the image keeps its full resolution, untouched. |
| **Quick edits** | One click to remove a background, restore faces, sharpen, or extend an image wider or taller. |
| **Compare and undo** | Before-and-after view, with every step reversible. |
| **Photo editor** | Crop, brush, heal, clone, dodge, blur, masks, filters and colour adjustments. |

### Control

| | |
| :--- | :--- |
| **Guides** | Follow the outline, depth, pose or sketch of a reference image (ControlNet for SDXL and SD 1.5). |
| **Characters** | Save a person from 1–4 photos and place them in new images. |
| **Workflows** | Open workflow files, or images with a workflow saved inside, from other AI image tools and run them with a simple form. |

### Library and tools

| | |
| :--- | :--- |
| **Model library** | 100+ curated models, plus Hugging Face and Civitai browsing. Resumable, verified downloads. |
| **Best for your computer** | Models suited to your hardware first; models too large for your memory are flagged. |
| **Your own models** | Use model files you already have, from your own folders or other AI image apps. |
| **Gallery** | Every image with its prompt, model and settings, ready to recreate. |
| **Problem reports** | Every error offers a report you can review before sending, with names, prompts and tokens removed. |
| **Automatic updates** | Imagica updates itself and restores the previous engine if an update fails. |
| **Stays awake** | The computer won't sleep in the middle of a job. |

<div align="center">

<a href="https://imagica.co.in/desktop"><img src="https://img.shields.io/badge/View%20more%20on%20imagica.co.in-6E56CF?style=for-the-badge" alt="View more on imagica.co.in" height="34" /></a>
&nbsp;
<a href="https://imagica.co.in/desktop"><img src="https://img.shields.io/badge/⬇%20%20Download%20Imagica%20Desktop-22C55E?style=for-the-badge" alt="Download Imagica Desktop" height="34" /></a>

</div>

## Model library

More than 100 models, each configured with its developer's recommended settings.

<details>
<summary><b>Photorealism</b></summary>

Juggernaut XL V9 · RealVisXL V4 and V5 · CyberRealistic XL · Playground v2.5 · ZavyChroma XL · AlbedoBase XL · Copax Timeless XL · NightVision XL · Realistic Vision v5.1 · EpiCRealism · EpiCPhotoGasm · Photon · AbsoluteReality · ICBINP · MajicMix Realistic · ChilloutMix · Kolors

</details>

<details>
<summary><b>Anime and illustration</b></summary>

Animagine XL 3.1 · Pony Diffusion V6 · Illustrious-XL · NoobAI-XL · Anything V5 · MeinaMix · Counterfeit v3 · ReV Animated · GhostMix · AbyssOrangeMix3 · Starlight XL Animated · DreamShaper XL and 8 · Openjourney v4 · NeverEnding Dream · Deliberate v2

</details>

<details>
<summary><b>Next-generation models</b></summary>

FLUX.1 Schnell and Dev · FLUX 2 Klein (4B and 9B) · Z-Image Turbo · Qwen-Image 2.1 and 2512 · Krea 2 (Turbo and Raw) · Ideogram 4 · Stable Diffusion 3.5 (Large and Medium) · SANA and SANA-Sprint · PixArt-Sigma · HunyuanDiT · Lumina-Next · AuraFlow · CogView4 · OmniGen · Janus-Pro

</details>

<details>
<summary><b>Fast models</b></summary>

SDXL Turbo · SDXL-Lightning · Juggernaut XL Lightning · RealVisXL Lightning · FLUX.1 Schnell · Krea 2 Turbo · LCM DreamShaper

</details>

<details>
<summary><b>Chinese art styles</b></summary>

GuoFeng3 (国风) · MoXin ink wash (墨心) · Guochao (国潮) · Taiyi (太乙)

</details>

<details>
<summary><b>Editing, guidance and characters</b></summary>

Qwen Image Edit · FLUX Kontext · FLUX Fill · SDXL and SD 1.5 Inpainting · CosXL Edit · InstructPix2Pix · Segment Anything · PhotoMaker v1 and v2 · InstantID · PuLID · IP-Adapter Plus · ControlNet (canny, depth, pose, scribble, line art, tile, normal map, QR) · AnyDoor · Paint-by-Example

</details>

<details>
<summary><b>Upscaling and restoration</b></summary>

Real-ESRGAN · 4x UltraSharp · 4x-AnimeSharp · SUPIR 4K · GFPGAN · CodeFormer · BiRefNet and RMBG 2.0 background removal

</details>

Each model keeps its own license, shown in the app before download. See the full list at [imagica.co.in/models](https://imagica.co.in/models).

## Node workflows

*Coming soon.* For professionals who want full control: every image Imagica makes is a workflow, a chain of steps such as *load model → prompt → generate → save*. The node editor shows those steps as connected blocks, so any part can be inspected and changed.

| Ready-made workflow | Purpose |
| :--- | :--- |
| **Text to Image** · **High Quality Image** | A new image from a prompt. |
| **Image to Image** | A new image from an existing one and a prompt. |
| **Edit a Picture** | Change what you describe, such as *"make it night"*, and keep the rest. |
| **Repaint an Area** | Replace a painted area with what you describe. |
| **Follow Outlines** | Follow the shapes, depth or pose of a reference image. |
| **Keep a Person** | New images of the person in a photo. |
| **Refine a Picture** | Lightly redraw an image with another model. |
| **Enhance (HD)** · **Enhance to 2K–4K** | Enlarge an image and add real detail. |
| **Fix Faces** | Redraw each face in full detail and blend it back. |
| **Upscale** | Enlarge an image up to 4×. |

- **Chain steps** in one run: generate, fix faces, enhance to 4K, upscale.
- **Swap models and add LoRAs** directly in the editor.
- **Ready-made parts** to drop in instead of building node by node.
- **Compare** models, seeds or settings side by side.
- **Missing models** are named and downloaded in one click.
- **Workflows saved in images**, so any image can be reopened and recreated.
- **Queue, tabs, undo, shortcuts** and live progress for every step.

<div align="center">

<a href="https://imagica.co.in/desktop"><img src="https://img.shields.io/badge/View%20more%20on%20imagica.co.in-6E56CF?style=for-the-badge" alt="View more on imagica.co.in" height="34" /></a>
&nbsp;
<a href="https://imagica.co.in/desktop"><img src="https://img.shields.io/badge/⬇%20%20Download%20Imagica%20Desktop-22C55E?style=for-the-badge" alt="Download Imagica Desktop" height="34" /></a>

</div>

## Roadmap

| | |
| :--- | :--- |
| **Video generation** | Create short videos from a prompt or an image, on your own device. |
| **Node workflows** | The visual workflow editor described above. |
| **Microsoft Store** | Install and update Imagica through the Microsoft Store. |

<details>
<summary><b>Planned video models: 24 models and 2 tools</b></summary>

| | |
| :--- | :--- |
| **Text to video** | Wan 2.1 and 2.2 · LTX-2.3 and 2.5 · HunyuanVideo 1.5 · Kandinsky 5 Lite · MiniMax H3 · FastH3 |
| **Image to video** | Wan 2.2 Image to Video · Wan 2.2 First and Last Frame · HunyuanVideo 1.5 · Kandinsky 5 Lite |
| **People and motion** | Wan 2.2 Talking Video · InfiniteTalk · HuMo · WanDancer · Wan Animate 2 |
| **Control and editing** | Wan 2.2 Fun Control and Camera · Wan Move · Wan VACE · Bernini-R Video Edit · VOID Object Removal |
| **Tools** | Frame interpolation (FILM) · Video upscaling (SeedVR2) |

</details>

<div align="center">

<a href="https://imagica.co.in/desktop"><img src="https://img.shields.io/badge/View%20more%20on%20imagica.co.in-6E56CF?style=for-the-badge" alt="View more on imagica.co.in" height="34" /></a>
&nbsp;
<a href="https://imagica.co.in/desktop"><img src="https://img.shields.io/badge/⬇%20%20Download%20Imagica%20Desktop-22C55E?style=for-the-badge" alt="Download Imagica Desktop" height="34" /></a>

</div>

## Download and install

<div align="center">

<a href="https://imagica.co.in/desktop"><img src="https://img.shields.io/badge/⬇%20%20Download%20Imagica%20Desktop-22C55E?style=for-the-badge" alt="Download Imagica Desktop" height="38" /></a>

<sub>For Windows, macOS and Linux at <a href="https://imagica.co.in/desktop">imagica.co.in/desktop</a>.</sub>

</div>

| System | File |
| :--- | :--- |
| **Windows 10 / 11** (64-bit) | `Imagica.Desktop_<version>_x64-setup.exe` or `.msi` |
| **macOS 14 Sonoma or later** (Apple Silicon) | `Imagica.Desktop_<version>_aarch64.dmg` |
| **Linux** (64-bit) | `.AppImage`, `.deb` or `.rpm` |

On first launch, Imagica downloads the AI engine for your hardware. After that, every downloaded model works offline.

<details>
<summary><b>Windows shows "Windows protected your PC"</b></summary>

New applications show this until they are widely installed. Select **More info**, then **Run anyway**.

</details>

<details>
<summary><b>macOS can't verify the developer</b></summary>

Select **Done**, open **System Settings › Privacy & Security**, and select **Open Anyway**. This is only needed once.

</details>

## System requirements

| | Minimum | Recommended |
| :--- | :--- | :--- |
| **Memory** | 8 GB | 16 GB or more |
| **Graphics** | Not required (runs on the processor, slowly) | NVIDIA RTX 3060 (8 GB) or better, or Apple Silicon |
| **Storage** | 4 GB | 20 GB or more on an SSD |

| Hardware | Acceleration |
| :--- | :--- |
| **NVIDIA**, including the RTX 50 series | CUDA |
| **Apple Silicon** (M1 and newer) | Metal |
| **AMD** on Linux | ROCm |
| **AMD and Intel** on Windows, and other systems | Processor |

Imagica installs its own Python and PyTorch, tested on your actual hardware, and never modifies other software on your computer. Intel-based Macs are not supported.

## Privacy and security

- **Your prompts and images stay on your device** and are never sent to another image service.
- **No account is required** to create images.
- **Problem reports are reviewed by you** before sending, with names, prompts and tokens removed.
- **Downloads are verified** for size and completeness before use.
- Full details: [Privacy policy](https://imagica.co.in/privacy).

## Technology

<div align="center">

![Tauri](https://img.shields.io/badge/Tauri_2-24C8DB?style=flat-square&logo=tauri&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)

</div>

```
  Imagica Desktop      React + TypeScript    Studio, photo editor, model library
        │
  Native core          Rust + Tauri          Downloads, setup, updates, hardware detection
        │
  Imagica Engine       Python + FastAPI      Model recipes, jobs, editing, workflows
        │
  Your hardware        PyTorch               CUDA · Metal · ROCm · CPU
```

- **Native and lightweight:** built with Tauri rather than a bundled web browser.
- **Resilient downloads:** resumable, size-checked and proxy-aware.
- **Safe updates:** a failed engine update rolls back automatically, without touching images or models.
- **Tested:** about 2,000 automated tests across the app, native core and engine.

## Release history

**25 releases since October 2026.** Recent highlights:

| Version | Highlights |
| :--- | :--- |
| **0.1.31** | Instant start-up, hardware overview cards and clearer setup errors. |
| **0.1.30** | Model-specific prompt tags for sharper results on about 65 models; the on-device prompt assistant; *Best for your computer*; problem reports. |
| **0.1.29** | Smooth generation on Mac; much lower memory use on AMD and Intel graphics on Windows; instant Stop. |
| **0.1.28** | Mac: reliable generation, full-screen mode and self-installing updates. Slower computers are no longer timed out. |

Full notes for every version are on the [Imagica Desktop page](https://imagica.co.in/desktop).

## FAQ

<details>
<summary><b>Does Imagica need an internet connection?</b></summary>

Only to download the app, its AI engine, models and updates. Creating and editing images works offline.

</details>

<details>
<summary><b>Do I need a powerful graphics card?</b></summary>

No. Imagica runs on any supported computer, and *Best for your computer* recommends models that fit. A dedicated graphics card, such as an NVIDIA RTX card, or an Apple Silicon Mac makes it much faster.

</details>

<details>
<summary><b>Can I use models I already have?</b></summary>

Yes. Imagica can use model files you have already downloaded, and you can browse Hugging Face and Civitai from within the app.

</details>

<details>
<summary><b>Where are my images saved?</b></summary>

In Imagica's gallery, with the prompt and settings for each image. You can also save a copy of every image to a folder of your choice.

</details>

<details>
<summary><b>Is an Intel Mac supported?</b></summary>

No. On-device AI requires a Mac with Apple Silicon (M1 or newer) and macOS 14 Sonoma or later.

</details>

More answers in the [Imagica FAQ](https://imagica.co.in/faq).

## Community and support

[**Imagica Build**](https://build.imagica.co.in) is our community program: create, test and shape Imagica together with the people who use it.

| | |
| :--- | :--- |
| **Product and downloads** | [Imagica Desktop](https://imagica.co.in/desktop) · [Models](https://imagica.co.in/models) · [imagica.co.in](https://imagica.co.in) |
| **About the company** | [About Ordryth](https://imagica.co.in/about) · [Partner with us](https://imagica.co.in/partner) |
| **Support and feedback** | [Help centre](https://imagica.co.in/support) · [Discord](https://discord.gg/xBducrKaPV) |
| **Imagica Build** | [build.imagica.co.in](https://build.imagica.co.in) · test new releases on your hardware |
| **Service status** | [status.imagica.co.in](https://status.imagica.co.in) |
| **Company updates** | [LinkedIn](https://www.linkedin.com/company/imagicastudio/) · [X](https://x.com/useimagica) · [YouTube](https://youtube.com/@useimagica) · [Instagram](https://www.instagram.com/useimagica/) |


<div align="center">

[![Website](https://img.shields.io/badge/imagica.co.in-6E56CF?style=for-the-badge&logo=googlechrome&logoColor=white)](https://imagica.co.in)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/xBducrKaPV)
[![X](https://img.shields.io/badge/@useimagica-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/useimagica)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/useimagica/)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@useimagica)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/imagicastudio/)

</div>

### Acknowledgements

Imagica is built on open source, including [PyTorch](https://pytorch.org), [Tauri](https://tauri.app) and [Hugging Face](https://huggingface.co). We thank everyone who builds open AI tools and trains and shares open models.

---

<div align="center">

<a href="https://imagica.co.in/desktop"><img src="https://img.shields.io/badge/⬇%20%20Download%20Imagica%20Desktop-22C55E?style=for-the-badge" alt="Download Imagica Desktop" height="38" /></a>

<br/><br/>

<sub><a href="https://imagica.co.in/privacy">Privacy</a> · <a href="https://imagica.co.in/terms">Terms</a> · <a href="https://imagica.co.in/license">License</a> · <a href="https://imagica.co.in/support">Support</a><br/><br/>© 2026 Ordryth · India · Imagica is a product of Ordryth.<br/>Built on open-source software. Each model is subject to its own license.</sub>

</div>
