<p align="center">
  <img src="applications/mockup-studio-pro/assets/icon.png" alt="Mockup Studio Pro" width="96" height="96">
</p>

<h1 align="center">Mockup Studio Pro</h1>

<p align="center">
  Professional 2D and 3D apparel mockup and garment design studio for Windows<br>
  by <strong>Raymart Hernandez</strong> · <a href="https://www.rxbyte.com">www.rxbyte.com</a>
</p>

<p align="center">
  <a href="https://github.com/rxbytecom/Mockup-Studio-Pro/releases/latest"><strong>⬇ Download the latest version</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/tutorial.md"><strong>📖 Tutorial</strong></a>
  &nbsp;·&nbsp;
  <a href="applications/mockup-studio-pro/README.md#feature-gallery"><strong>🖼 Features</strong></a>
</p>

<p align="center">
  <img src="applications/mockup-studio-pro/screenshots/tutorial-03-design-in-3d.jpg" alt="Mockup Studio Pro: designing a streetwear tee in 3D" width="100%">
</p>

---

## About this repository

This is the official download page for **Mockup Studio Pro**. It contains documentation, version information and checksums. The application files themselves (installer and portable executable) are published as **[GitHub Releases](https://github.com/rxbytecom/Mockup-Studio-Pro/releases)**.

The repository holds no source code. Detailed documentation for the application is in [`applications/mockup-studio-pro/`](applications/mockup-studio-pro/).

## Application overview

| Application | Description | Latest version | Status | Download |
| --- | --- | --- | --- | --- |
| **[Mockup Studio Pro](applications/mockup-studio-pro/)** | 2D and 3D apparel mockup and garment design studio for Windows, fully offline | **1.1.0** | ✅ Released | [Release `mockup-studio-pro-v1.1.0`](https://github.com/rxbytecom/Mockup-Studio-Pro/releases/tag/mockup-studio-pro-v1.1.0) |

### Mockup Studio Pro, version 1.1.0

Design apparel in 2D and 3D: choose a garment, drop in artwork, customise it, inspect it in 3D, and export mockup images or flat, print-ready production files.

**What's new in 1.1.0**

- 🆕 **Halftone tool:** print-ready dots in the original colours or one ink, as PNG or SVG
- ✨ **AI Mockup-to-Print:** every garment part is found and flattened automatically, then you choose which parts to generate with your AI provider
- ✨ **Send to 3D colour knockout:** remove several colours at once, and fix any area by hand

**Main features**

- 23 garment templates, custom garments, and patch, flap and pen pockets
- Artwork import (PNG, JPG, SVG, WEBP, BMP, GIF, PSD, PDF), text, shapes, patterns and effects
- Offline AI tools: background removal, upscaling and vectorising, plus a halftone tool
- AI Mockup-to-Print: turns customer mockups into print-ready artwork (optional cloud AI generation)
- 13 procedural fabrics, print looks (DTF, DTG, screen, sublimation, vinyl, embroidery), washes and fabric gradients
- 3D preview modes, presentations, path-traced catalog renders, photo mockups and 360° MP4 video
- Print-ready export (PNG, TIFF, PDF, SVG, PSD, DXF) at exact physical sizes, with ICC CMYK colour management
- Production layout sheets, tech pack PDF, a cutting-pattern audit and a complete design package

### Screenshots

| Realistic 3D garments | 3D and flat pattern views |
| --- | --- |
| ![Hoodie in 3D](applications/mockup-studio-pro/screenshots/feature-hoodie.jpg) | ![3D view above the flat layout](applications/mockup-studio-pro/screenshots/tutorial-05-design-areas.jpg) |
| **Full sublimation** | **Print-ready export** |
| ![Sublimation jersey](applications/mockup-studio-pro/screenshots/feature-sublimation.jpg) | ![Print-ready export](applications/mockup-studio-pro/screenshots/tutorial-10-print-export.jpg) |
| **AI Mockup-to-Print** | **Production layout** |
| ![AI reconstruction](applications/mockup-studio-pro/screenshots/feature-ai-reconstruction.jpg) | ![Production layout](applications/mockup-studio-pro/screenshots/feature-production-layout.jpg) |

### Videos

| 🎬 Halftone *(new in 1.1.0)* · 0:28 | 🎬 AI Reconstruction tutorial · 2:47 |
| --- | --- |
| [![Watch the Halftone video](applications/mockup-studio-pro/screenshots/video-halftone.jpg)](applications/mockup-studio-pro/videos/halftone.mp4) | [![Watch the AI Reconstruction tutorial](applications/mockup-studio-pro/screenshots/video-ai-reconstruction-tutorial.jpg)](applications/mockup-studio-pro/videos/ai-reconstruction-tutorial.mp4) |

Click a picture to play the video.

**Mockups exported with the app:**

![Exported mockups](applications/mockup-studio-pro/screenshots/mockup-gallery.jpg)

➡ More screenshots: [Feature gallery](applications/mockup-studio-pro/README.md#feature-gallery)

### Getting started

New to Mockup Studio Pro? Follow the **[step-by-step tutorial](docs/tutorial.md)**: choose a garment, add artwork and text, set colours and fabric, and export mockups and print files.

| Download | File | Size |
| --- | --- | --- |
| Installer (recommended) | `MockupStudioPro-Setup-1.1.0.exe` | 325 MiB |
| Portable (no installation) | `MockupStudioPro-Portable-1.1.0.exe` | 311 MiB |

Full details: [applications/mockup-studio-pro/README.md](applications/mockup-studio-pro/README.md)

## Technical information

### Supported operating systems

| Operating system | Status |
| --- | --- |
| Windows 11, 64-bit (x64) | ✅ Tested |
| Windows 10, 64-bit (x64) | ⚠️ Not tested |
| 32-bit Windows, Windows on ARM, macOS, Linux | ❌ Not supported (no builds) |

### System requirements (Mockup Studio Pro)

| Requirement | Detail |
| --- | --- |
| Processor architecture | x64 |
| Disk space | About 700 MB when installed |
| Graphics | Tested on an NVIDIA GPU. Low-end graphics hardware has not been tested. A GPU with WebGPU or WebGL support is recommended for 3D and AI features. |
| Internet | Not required. The app works fully offline (only the optional AI redraw feature uses an online image provider). |
| Additional runtimes | None. Every runtime is bundled in the installer. |

### Installation

1. Open the [Releases](https://github.com/rxbytecom/Mockup-Studio-Pro/releases) page and choose the release for the application.
2. Under **Assets**, download the installer (`…-Setup-….exe`) or the portable build (`…-Portable-….exe`).
3. Optional: check the file against the SHA-256 checksum published in the release notes and in the application folder.
4. Run the file. The builds are **not code-signed**, so Windows SmartScreen may show *"Windows protected your PC"*. Select **More info → Run anyway**.

The full guide is in [docs/installation-guide.md](docs/installation-guide.md).

### Updating

The applications do not update themselves. To update, download the newer installer from Releases and run it over the existing installation. Your projects and settings are kept. For the portable build, replace the `.exe` and keep its data folder beside it.

### Troubleshooting

See [docs/troubleshooting.md](docs/troubleshooting.md).

## Repository structure

```text
Mockup-Studio-Pro/
├── README.md                       This file
├── CHANGELOG.md                    Changes to this repository and its applications
├── applications/
│   └── mockup-studio-pro/
│       ├── README.md               Application documentation
│       ├── version.txt             Current version and build information
│       ├── SHA256SUMS.txt          Checksums of the released files
│       ├── assets/icon.png         Application icon
│       ├── screenshots/            Tutorial and feature screenshots
│       └── videos/                 Feature and tutorial videos
├── docs/
│   ├── tutorial.md                 Step-by-step tutorial with screenshots
│   ├── installation-guide.md
│   ├── application-guide.md
│   └── troubleshooting.md
└── releases/
    └── release-notes.md            Release history for all applications
```

## Releases and versioning

- Each application has its own release series, tagged `<application>-v<version>` (for example `mockup-studio-pro-v1.0.0`).
- Versions follow [Semantic Versioning](https://semver.org/).
- The newest release of each application is marked in the application table above and in [releases/release-notes.md](releases/release-notes.md). Earlier releases stay available for reference.

## Support

- Website: [www.rxbyte.com](https://www.rxbyte.com)
- E-mail: raymarthernandez08@gmail.com

---

<sub>Copyright © 2026 Raymart Hernandez. All rights reserved. The applications are distributed as compiled binaries only.</sub>
