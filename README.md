<div align="center">

# PNG & GLB 3D Particle Studio

**English** | [简体中文](./README_ZH.md)

An interactive single-file WebGL / Three.js particle studio that transforms **PNG/JPG/WebP patterns** and **GLB/GLTF 3D models** into shimmering, hand-gesture-controlled 3D particle clouds — zero build step required.

</div>

## Features

- **Batch Multi-Format Import**: Click or drag-and-drop `PNG`, `JPG`, `WebP` images and `GLB` / `GLTF` 3D models (including Draco-compressed meshes) anywhere on screen. Manage assets via the thumbnail queue (switch, delete, clear).
- **Smart Pixel & Surface Sampling**:
  - **Images**: Pixel-level sampling with optional automatic black-background removal.
  - **3D Models (GLB/GLTF)**: Area-weighted uniform triangle sampling that extracts textures or vertex colors, spatially sorted for smooth morphing between assets.
- **Custom GLSL Shaders & Ambient Stardust**:
  - **Main Particles**: Luminance-weighted particle sizing, twinkling highlights, and 3D curl-based dispersion and reformation.
  - **Background Stardust**: Soft floating starfield with real-time controls for count, opacity, size, speed, and color.
- **Webcam Hand-Gesture Interaction (MediaPipe Hands)**: Control particles touch-free in real time (optional 5-fingertip halo cursors).
- **Playback & Clean-Play Mode**: Scrubbable timeline bar, Pause/Resume, Replay, Loop toggle, Reset Camera, and **Clean-Play Mode** (`Enter` or `H` to hide all UI and cursor for clean recording; `Esc` to exit).
- **Preset Management**: Save settings locally in the browser, export/import JSON parameter presets, or reset to defaults.

## Hand Gesture Controls

| Gesture | Action |
| :--- | :--- |
| **Open 5 Fingers & Wave** | Disperse particles into flowing streams following all 5 fingertips |
| **Two Fingers Together & Move** | Rotate and subtly tilt the 3D view |
| **Index Finger Point Left / Right** | Switch to previous / next asset (or trigger a wave surge on a single asset) |
| **Closed Fist** | Reform the pattern; hold for **0.8s** to reset the camera view |

## Quick Start

### Option 1: Try Online (GitHub Pages)

Once GitHub Pages is enabled, open the live demo link shown in the repository's **About** panel, then drag and drop your own PNG/GLB files — or download the sample files from the [`assets/`](./assets) folder (`demo-pattern.png` and `demo-model.glb`) to test immediately.

### Option 2: Run Locally

1. Download or clone this repository to your computer.
2. Open `index.html` in a modern browser (Chrome / Edge / Firefox).
   > **Note on Webcam Gestures**: Browser security requires `HTTPS` or `localhost` to access the webcam. If you want to use MediaPipe hand gestures locally, serve the folder with a local server (e.g., VS Code **Live Server** extension or `python -m http.server 8000`) instead of opening via `file://`.

## Project Structure

```text
png-glb-particle-studio/
├── index.html                 # Complete single-file application
├── README.md                  # English documentation
├── README_ZH.md               # Chinese documentation
├── LICENSE                    # MIT License (code) + CC BY-NC 4.0 notice (assets)
├── assets/
│   ├── demo-pattern.png       # Sample pattern image (non-commercial demo)
│   └── demo-model.glb         # Sample 3D model (non-commercial demo)
└── prompts/
    ├── prompt-en.txt          # Original design prompt (English)
    └── prompt-zh.txt          # Original design prompt (Chinese)
```

## Tech Stack

- **Rendering & 3D**: Three.js r128, `GLTFLoader`, `DRACOLoader`, Custom GLSL Shaders
- **Hand Tracking**: MediaPipe Hands
- **Architecture**: Zero-dependency single-file HTML / CSS / JavaScript

## License & Author

- **Author**: 知意TRW (`@Thearaewynn`)
- **Source Code**: Licensed under the [MIT License](./LICENSE).
- **Sample Assets (`assets/demo-pattern.png`, `assets/demo-model.glb`)**: Licensed under **CC BY-NC 4.0** — for **non-commercial learning and demonstration only**.
