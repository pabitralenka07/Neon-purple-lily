<div align="center">

# Neon Purple Lily: 3D Parametric Botanical Animation Renderer

[![GitHub Repo](https://img.shields.io/badge/GitHub-Neon--purple--lily-181717?style=flat&logo=github&logoColor=white)](https://github.com/pabitralenka07/Neon-purple-lily)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat&logo=ffmpeg&logoColor=white)

**A pure-CPU 3D procedural animation renderer that constructs and grades a blooming *Lilium orientalis* bouquet in neon violet using Python, NumPy, OpenCV, and FFmpeg.**

[Preview Image](preview.png) • [Architecture](#-system-architecture) • [Quick Start](#-quick-start-local-development) • [Special Capabilities](#-special-capabilities)

<br />

<img src="preview.png" alt="Neon Purple Lily — Stage 05 Preview" width="320" />

<!-- TODO: add Live Demo URL if a hosted video or interactive web demo is published -->

</div>

---

## 📋 Table of Contents

- [🚀 Overview](#-overview)
- [✨ Key Features](#-key-features)
- [🏗️ System Architecture](#-system-architecture)
- [💻 Technology Stack](#-technology-stack)
- [📂 Project Directory Structure](#-project-directory-structure)
- [⚡ Quick Start (Local Development)](#-quick-start-local-development)
- [🤖 Special Capabilities](#-special-capabilities)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [🙏 Acknowledgments](#-acknowledgments)
- [👤 Author](#-author)

---

## 🚀 Overview

`errorythm_lily_neon_purple.py` procedurally models a multi-bloom Oriental Lily bouquet in 3D without external 3D engines or mesh assets, then renders a vertical 9:16 animation with wireframe-to-surface materialization and neon-purple color grading.

- **Build Parametric 3D Flora:** Generates twist-free cubic Bezier stems, arched lanceolate leaves, nested inner/outer tepals, stamens, a 3-lobed pistil, and buds directly in NumPy arrays.
- **Render on Pure CPU:** Uses a subpixel painter's algorithm (`SUBPIX = 8`) in OpenCV with two-sided Blinn-Phong lighting, Fresnel rim, and subsurface scattering (SSS).
- **Stage Progressive Animation:** Animates wireframe isolines, surface growth wavefronts, tepal unfurling, floating pollen particles, and a 13-second camera orbit across 390 frames (`1080x1920` at `30` fps).
- **Export Preview or MP4:** Writes 4 fast keyframe PNGs with `--preview` or pipes raw `bgr24` frames across up to 8 worker processes straight into `ffmpeg` for H.264 MP4 output.

---

## ✨ Key Features

### 1. Parametric 3D Botanical Geometry

- **Twist-free stems and pedicels:** `generate_stem_tube` sweeps 6-ribbed tubular meshes along cubic Bezier splines using `eval_cubic_bezier` and parallel-transport `compute_bishop_frame` (`3` main stems at `38x13`, `5` pedicels at `22x11`).
- **Lanceolate foliage:** `generate_lanceolate_leaf` creates `15` arched, twisted leaves (`36x17`) with central midrib folds and parallel venation color gradients.
- **High-density Oriental lily tepals:** `generate_lily_tepal` generates `84x41` curved blades for `3` blooms (`stargazer`, `soft_rose`, and `blush_ivory` variants) with non-intersecting inner/outer whorl spacing, nectary furrows, marginal ruffling, and `68` inner / `46` outer raised papillae spots per tepal.
- **Stamens, pistil, and buds:** `generate_stamens_and_pistil` builds `1` central style with a 3-lobed stigma (`28x13`) plus `6` curved filaments (`22x8`) and bilobed anthers (`14x10`) per flower; `generate_lily_bud` adds `2` 3-ribbed buds (`34x21`).

### 2. Software Rasterizer & Studio Lighting

- **Subpixel painter's algorithm:** `render_frame` projects 3D points into `1080x1920` screen space, sorts active quads back-to-front by mean corner `z_depth`, expands quad corners by `0.55` px to seal gaps, and rasterizes them with `cv2.fillConvexPoly` (`SHIFT = 3`, `SUBPIX = 8`).
- **Interleaved papillae rendering:** Oval papillae are depth-sorted alongside surface quads and drawn with anti-aliased `cv2.ellipse` aligned to local longitudinal screen tangents.
- **Botanical studio shader:** `compute_lighting` combines two-sided normals, warm key and cool fill directional lights, Fresnel + back-transmission SSS, waxy cuticle Blinn-Phong specular highlights, and soft shoulder tone-mapping.
- **Cinematic camera orbit:** Smoothly pans `cam_target`, eases `cam_dist` from `5.05` to `4.85`, and sweeps camera `azimuth` and `elevation` via `smootherstep` across `TOTAL_FRAMES = 390`.

### 3. Post-Processing, Telemetry & Export

- **Wireframe & particle passes:** Composites depth-sorted `wire_lines` onto `wire_layer` (fading out between `9.6s` and `11.4s`), adds `65` drifting ambient pollen particles plus up to `260` construction wavefront sparks with `cv2.GaussianBlur` (`sigmaX=3.2`), and applies a highlight bloom pass (`sigmaX=18.0`).
- **Neon-purple luminance grade:** `apply_neon_purple_grade` maps frame luminance through a 6-stop black-plum to electric-violet/near-white LUT and overlays a soft violet aura (`sigmaX=16.0`).
- **Specimen HUD overlay:** `draw_botanical_hud` draws `LILIUM ORIENTALIS // SPECIMEN NO. 04`, active stage titles, mathematical captions, and a progress bar inside the top and bottom 9:16 safe zones.
- **Multiprocess FFmpeg pipeline:** `render_full_video` initializes `SCENE_ELEMENTS` once per `multiprocessing.Pool` worker (up to `8` processes) and streams raw `bgr24` frames into `ffmpeg` (`libx264`, `-preset medium`, `-crf 17`, `yuv420p`, `+faststart`).

---

## 🏗️ System Architecture

```text
+-----------------------------------------------------------------------------+
|                    errorythm_lily_neon_purple.py (CLI)                      |
+--------------------------------------+--------------------------------------+
                                       |
          +----------------------------+----------------------------+
          | --preview (4 keyframes)                                 | default (390 frames)
          v                                                         v
+-----------------------------+                       +-------------------------------+
|  render_preview_keyframes   |                       |       render_full_video       |
|  frames at 1.8, 3.8,        |                       |   mp.Pool (<= 8 workers)      |
|  6.4, 11.5 seconds          |                       |   init_worker() -> scene      |
+--------------+--------------+                       +---------------+---------------+
               |                                                      |
               +----------------------+-------------------------------+
                                      v
+-----------------------------------------------------------------------------+
|                       Per-Frame Pipeline: render_frame()                    |
|                                                                             |
|  [build_lily_bouquet_scene] -> Stems, Leaves, Tepals, Stamens, Buds         |
|              |                                                              |
|              v                                                              |
|  [project_points + compute_lighting] -> Painter's Z-sort + Subpixel Quads   |
|              |                          + Interleaved cv2.ellipse Papillae  |
|              v                                                              |
|  [Wireframe + Pollen/Wavefront Particles + Bloom]                           |
|              |                                                              |
|              v                                                              |
|  [apply_neon_purple_grade] -> 6-Stop Luminance LUT + Violet Blur Aura       |
|              |                                                              |
|              v                                                              |
|  [draw_botanical_hud] -> Stage Telemetry + Progress Bar (BGR uint8)         |
+--------------+---------------------------------------+----------------------+
               |                                       |
               v                                       v
+-----------------------------+       +---------------------------------------+
|  cv2.imwrite()              |       |  stdin rawvideo (bgr24, 1080x1920)    |
|  lily_preview/preview_*.png |       |  -> ffmpeg (libx264, -crf 17)         |
+-----------------------------+       |  -> lily_3d_botanical_animation.mp4    |
                                      +---------------------------------------+
```

---

## 💻 Technology Stack

No dependency manifest (`requirements.txt` or `pyproject.toml`) is currently committed in the repository; the table below lists the libraries imported by `errorythm_lily_neon_purple.py` and the versions verified in local execution.

<!-- TODO: add requirements.txt or pyproject.toml to pin numpy and opencv-python versions -->

| Layer | Technologies | Responsibility |
| :--- | :--- | :--- |
| Language & Parallelism | Python (`3.13.0` verified), `math`, `time`, `subprocess`, `multiprocessing` | Parametric math, CLI entry point, and multi-worker frame rendering |
| Numerical Geometry | NumPy (`2.2.1` verified) | Vectorized Bezier evaluation, Bishop transport frames, mesh generation, and lighting math |
| Rasterization & Post-FX | OpenCV / `cv2` (`4.13.0` verified) | Subpixel polygon filling, anti-aliased polylines/ellipses, Gaussian blur bloom, HUD text, and neon-purple LUT grading |
| Video Encoding | FFmpeg (`8.1` verified, `libx264`) | Encodes streamed `bgr24` frames to `yuv420p` H.264 MP4 with `+faststart` |

---

## 📂 Project Directory Structure

```text
Neon Purple Lily/
├── errorythm_lily_neon_purple.py   # Parametric 3D bouquet geometry, shader, renderer, and CLI
├── preview.png                     # Static 1080x1920 specimen preview image (Stage 05)
├── LICENSE                         # MIT License (Copyright 2026 Pabitra Lenka)
├── README.md                       # Project documentation
├── .gitignore                      # Excludes Python caches, preview directory, and rendered MP4
├── lily_preview/                   # [gitignored, generated by --preview] Keyframe PNG outputs
└── lily_3d_botanical_animation.mp4 # [gitignored, generated by default] 13s 1080x1920 MP4 render
```

---

## ⚡ Quick Start (Local Development)

### Prerequisites

- **Python 3** with `numpy` and `opencv-python` installed (verified with Python `3.13.0`, `numpy 2.2.1`, `opencv-python 4.13.0`).
- **FFmpeg** installed and available on `PATH` (verified with `ffmpeg 8.1` with `libx264` support; required for full MP4 export).

> **macOS note:** If your default Homebrew Python raises an OpenCV/protobuf `ImportError` on `import cv2`, run with a clean Python installation or virtual environment where `numpy` and `opencv-python` load properly (for example `/Library/Frameworks/Python.framework/Versions/3.13/bin/python3`).

### 1. Clone & Install Dependencies

```bash
git clone https://github.com/pabitralenka07/Neon-purple-lily.git # Clone the repository
cd Neon-purple-lily                                            # Enter the project directory
python3 -m venv .venv                                          # Create a virtual environment
source .venv/bin/activate                                      # Activate the environment (macOS/Linux)
pip install numpy opencv-python                                # Install required Python packages
```

### 2. Render Preview Keyframes (`--preview`)

Renders 4 keyframes at `1.8s`, `3.8s`, `6.4s`, and `11.5s` into `lily_preview/` for quick visual inspection:

```bash
python3 errorythm_lily_neon_purple.py --preview                # Writes lily_preview/preview_*.png
```

### 3. Render the Full 13-Second Video

Renders all `390` frames (`1080x1920`, `30` fps) across up to `8` worker processes and encodes `lily_3d_botanical_animation.mp4`:

```bash
python3 errorythm_lily_neon_purple.py                          # Writes lily_3d_botanical_animation.mp4
```

---

## 🤖 Special Capabilities

### 5-Stage Progressive Construction Timeline (`0.0s` → `13.0s`)

The HUD (`draw_botanical_hud`) and element timing windows (`wire_t0..wire_t1`, `surf_t0..surf_t1`, `stamen_t0..stamen_t1`) choreograph the botanical build in five stages:

| Time Window | HUD Stage | Active Scene Construction |
| :--- | :--- | :--- |
| `0.0s – 2.3s` | `STAGE 01 // VASCULAR STEMS & LANCEOLATE FOLIAGE` | 3 main stems, 5 pedicels, and 15 lanceolate leaves begin wireframe and surface growth |
| `2.3s – 4.6s` | `STAGE 02 // 3D TEPAL ISOLINE BLUEPRINT` | 18 lily tepals (`3` blooms × `6` tepals) and `2` buds trace parametric `(u, v)` wireframe isolines |
| `4.6s – 7.8s` | `STAGE 03 // SUBSURFACE PIGMENTATION & PAPILLAE` | Tepal surfaces materialize with glowing wavefront edges, unfurl from `P_closed` to `P`, and reveal papillae |
| `7.8s – 10.2s` | `STAGE 04 // ANDROECIUM ANTHERS & TRILOBED STIGMA` | Central pistils, curved filaments, and pollen-dusted anthers materialize inside each bloom |
| `10.2s – 13.0s` | `STAGE 05 // COMPLETE BOTANICAL SPECIMEN REVEAL` | Wireframes fade out (`9.6s–11.4s`) while the camera completes its orbit around the full bouquet |

### Luminance-to-Neon-Purple Grading (`apply_neon_purple_grade`)

After compositing shading, wireframes, pollen particles, and highlight bloom, `apply_neon_purple_grade` converts the frame to scalar luminance and interpolates each channel across 6 BGR stops before adding a blurred electric-violet glow (`(255, 28, 145)`):

| Normalized Luminance Stop | Palette BGR | Visual Tone |
| :--- | :--- | :--- |
| `0.00` | `(12, 3, 18)` | Black-plum shadows |
| `0.18` | `(72, 0, 34)` | Deep violet |
| `0.42` | `(255, 0, 101)` | Saturated electric purple |
| `0.68` | `(247, 85, 168)` | Vivid violet-lavender |
| `0.88` | `(255, 180, 216)` | Bright lavender |
| `1.00` | `(255, 232, 243)` | Soft near-white highlights |

---

## 🤝 Contributing

Contributions, shader tweaks, and new botanical presets are welcome.

1. **Fork** the repository on GitHub.
2. **Create a branch** for your change (`git checkout -b feat/your-change`).
3. **Commit** your updates with a clear message (`git commit -m "Add your change"`).
4. **Push** your branch (`git push origin feat/your-change`) and open a Pull Request.

---

## 📄 License

Neon Purple Lily is open-source software licensed under the [MIT License](LICENSE).

---



<div align="center">

### 👤 Author

**Pabitra Lenka**

[![GitHub](https://img.shields.io/badge/GitHub-pabitralenka07-181717?style=flat&logo=github)](https://github.com/pabitralenka07)

<!-- TODO: add LinkedIn / portfolio / email -->

⭐ If you find this project useful, please give it a star!

</div>
