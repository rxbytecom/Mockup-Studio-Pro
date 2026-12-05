# Mockup Studio Pro

> Professional 2D and 3D apparel mockup and garment design studio for Windows.

| | |
| --- | --- |
| **Current version** | 1.1.0 |
| **Developer** | Raymart Hernandez |
| **Platform** | Windows, 64-bit (x64) |
| **Download** | [Release `mockup-studio-pro-v1.1.0`](https://github.com/rxbytecom/Mockup-Studio-Pro/releases/tag/mockup-studio-pro-v1.1.0) |
| **Status** | ✅ Released |
| **Tutorial** | [Step-by-step tutorial with screenshots](../../docs/tutorial.md) |

![Mockup Studio Pro: designing a streetwear tee in 3D](screenshots/tutorial-03-design-in-3d.jpg)

## Overview

Mockup Studio Pro is a Windows desktop application for designing apparel in 2D and 3D. You choose a garment, drop in artwork, customise it, inspect it in 3D, and export mockup images or flat, print-ready production files. It works fully offline.

## Description

Every design is built on flat garment panels measured in real units. The 2D editor, the 3D preview and every export draw from the same panels, so what you see in 3D matches what goes to print. Mockups are made for customers and marketing. Print-ready files, production layouts and tech packs are made for printers and sewing rooms.

## Main features

**Garments and design**
- 23 garment templates (T-shirts, polos, hoodies, sweatshirts and more), plus custom garments (adjust measurements or import a JSON definition)
- Patch, flap and pen pockets on the body or sleeves, each one its own printable panel
- Neck label: woven tag or printed (tagless) label
- Artwork: PNG, JPG, SVG, WEBP, BMP, GIF, PSD and PDF by drag-and-drop, dialog or clipboard. Move, resize, rotate, flip, crop, erase, group, lock, blend, and wrap across side seams.
- Text with installed and imported fonts (curvature, outline, shadow, spacing), shapes, pen paths, built-in graphics, patterns and effects

**AI and image tools** (offline, except the cloud AI features marked *Cloud*)
- Remove background (AI subject cut-out, or exact colour keying for logos)
- Vectorize to SVG, and upscale ×2–×4 (AI enhance or classic resampling)
- **Halftone** *(new in 1.1.0)*: turns artwork into print-ready dots, in its original colours or one ink colour, with round, square, diamond, ellipse or line dots, size in mm, angle, and PNG or SVG output
- AI Mockup-to-Print: finds the garment in a customer's mockup and flattens every part (front, back, sleeves, collar, bands) at print size. Tick the parts you want and **Generate** them with your AI image provider *(Cloud)*, then touch up areas with AI redraw *(Cloud)*, Restore original, Colour or Erase
- Send to 3D with colour knockout *(improved in 1.1.0)*: remove several colours at once, pick them from the image, and fix any area by hand with click or brush remove and restore

**Look and presentation**
- 13 procedural fabrics, plus print looks: DTF, DTG, screen, sublimation, vinyl and embroidery simulation
- Washes (vintage, stone, acid, enzyme, mineral, garment-dyed and more) and 2–5 colour fabric gradients
- 3D: seven preview modes, ten camera angles, saved cameras, turntable, lighting controls, and invisible mannequin, floating, hanger, mannequin and flat-lay presentations
- Catalog render: path-traced studio photos in several sizes and quality levels
- Photo mockup: place the design on real photos of blank garments
- Scene light patterns on the backdrop (window, blinds, leaves and more)

**Export and production**
- Mockup export: PNG, JPG and WEBP up to 8192 px, transparency, multiple views, 360° frame sequence
- 360° MP4 turntable video (4:5, 9:16, 1:1, 16:9)
- Print-ready export at exact physical sizes: PNG, TIFF, vector PDF, SVG, layered PSD and DXF cutting lines (up to 32000 px per side)
- ICC colour management: CMYK TIFF, PDF and PSD with embedded output profiles (FOGRA39, GRACoL 2006, SWOP 2006, FOGRA47, or your printer's own profile), soft proof and gamut report
- Pre-export check with one-click fixes
- Cutting-pattern audit: "Production-ready" appears only when every piece and seam passes
- Production layout sheet, tech pack PDF, and a complete design package folder

**Workflow**
- Projects (`.msp3d`) with embedded artwork, autosave, crash recovery, templates and recent projects
- Asset library with folders, tags, favourites and search. Presets, undo history, customisable shortcuts, dark and light themes.
- Built-in help (`F1`) and a guided tutorial (**Help → Start tutorial**)

## Feature gallery

Screenshots are from Mockup Studio Pro 1.0.0 and 1.1.0, using the built-in sample projects and the developer's own mockups.

### Realistic 3D garments

Hoodies, T-shirts, polos and sports jerseys with real fabric, stitching and lighting. Drag to rotate, and pick any camera angle.

| Hoodie | Polo shirt |
| --- | --- |
| ![Hoodie design in 3D](screenshots/feature-hoodie.jpg) | ![Polo shirt design in 3D](screenshots/feature-polo.jpg) |
| **Team jersey** | **Full sublimation** |
| ![Team jersey with name and number](screenshots/feature-jersey.jpg) | ![All-over sublimation print with camo pattern](screenshots/feature-sublimation.jpg) |

### 3D and flat 2D pattern views

Every design lives on the real pattern pieces. Edit in the 3D view or on the flat layout. Both update together, and the flat pieces are exactly what gets printed.

| Stacked: 3D above 2D | Flat pattern layout |
| --- | --- |
| ![3D view stacked above the flat layout](screenshots/tutorial-05-design-areas.jpg) | ![Flat 2D pattern layout of a hoodie](screenshots/feature-flat-layout.jpg) |

### Colours, gradients and fabrics

Solid colours or shoulder-to-hem gradients, a colour per panel, stitching, and 13 fabrics with adjustable material and cloth simulation.

| Colours | Fabric |
| --- | --- |
| ![Colors tab](screenshots/tutorial-06-colors.jpg) | ![Fabric tab](screenshots/tutorial-07-fabric.jpg) |

### Garment measurements

Adjust the garment's measurements in the **Garment** tab. Pattern pieces and production files follow.

![Measurements and seams](screenshots/feature-measurements.jpg)

### Mockup export

Realistic images from any angle, up to 8192 px, with a transparent or scene background, plus a 360° spin sequence.

![Mockup export dialog](screenshots/tutorial-09-mockup-export.jpg)

![Exported mockups](screenshots/mockup-gallery.jpg)

### High-quality render

Render the current camera angle at high resolution, and copy it or save it as PNG.

![Render](screenshots/feature-render.jpg)

### Print-ready export with pre-export check

Exact physical sizes in mm, cm or inches at any DPI, with bleed, seam allowance and safe margin. PNG, TIFF, PDF, SVG, PSD and DXF, with CMYK through ICC profiles. The pre-export check flags problems before you print.

![Print-ready export](screenshots/tutorial-10-print-export.jpg)

### Production layout sheet

All panels on one sheet with labels, sizes, cut and sewing lines, and registration marks, ready for the printer.

![Production layout export](screenshots/feature-production-layout.jpg)

### AI Mockup-to-Print reconstruction *(updated in 1.1.0)*

Turn a customer's mockup or photo back into print-ready artwork.

1. **Add images:** add the mockup. The app finds the garment and flattens every part (front, back, sleeves, collar, bands, neck tape) onto its pattern piece at real size. No AI credits are used in this step.
2. **Generate with AI** *(Cloud)*: tick the parts you want under **Designs**, choose your AI image provider and model (default: Magnific Nano Banana Pro), and click **Generate N selected**. Each part uses one AI image, and each result is added as a new design under its part.
3. **Touch up:** select an area with the Brush, Freehand or Rectangle tool, then use **AI redraw** *(Cloud)*, **Restore original**, **Colour** or **Erase**. Undo, Redo and **Reset reconstruction** are always available.
4. **Use the design:** download it, convert it to vector, or send it to the 3D mockup.

> The *Cloud* features need an account with an AI image provider (set it up under **Set up AI providers…**), and they use that provider's credits. Everything else runs offline.

![AI Reconstruction: parts found and flattened, ready to generate](screenshots/feature-ai-generate-parts.jpg)

**Example result.** Before: the customer's front-and-back mockup is uploaded and analysed.

![Before: customer mockup being analysed](screenshots/feature-ai-reconstruction-before.jpg)

After: the back design, extracted as clean, print-ready artwork (69 × 85 cm). This screenshot is from version 1.0.0.

![After: print-ready design extracted](screenshots/feature-ai-reconstruction-after.jpg)

### Send to 3D with colour knockout *(improved in 1.1.0)*

Place a reconstructed design on any 3D garment and remove its background colours: list several colours (or pick them from the image), set tolerance and edge softness, and clean up leftover specks. Then fix any spot by hand with **Click to remove / restore** and **Brush remove / restore**. Both previews zoom with the mouse wheel.

🎬 **Watch the AI Reconstruction tutorial** (2:47): from a customer's mockup to print files, a 3D mockup and a production export in 10 steps, including Send to 3D mockup.

[![Watch the AI Reconstruction tutorial](screenshots/video-ai-reconstruction-tutorial.jpg)](videos/ai-reconstruction-tutorial.mp4)

### Halftone *(new in 1.1.0)*

Turn any image layer into halftone dots for screen printing and DTF. Keep the artwork's **original colours** or use **one ink colour**. Size the dots by opacity or darkness, choose the dot shape (round, square, diamond, ellipse or line), and set the dot size in mm (with LPI shown), angle, smallest and largest dot, brightness and contrast. Output a PNG image or an SVG vector. Select an image layer, then click **Halftone** in the inspector.

🎬 **Watch the Halftone video** (0:28):

[![Watch the Halftone video](screenshots/video-halftone.jpg)](videos/halftone.mp4)

### Export everything in one place

![Export options](screenshots/tutorial-08-export-hub.jpg)

## Editions

The installer is free to download and use.

| | Free version | Activated (licensed) |
| --- | --- | --- |
| Previews and exported files | Carry a "FREE VERSION" watermark | No watermark |
| Editable garments | Basic T-Shirt (other garments can be previewed) | All garments |
| Export | Mockup export (images, current view, 360° spin sequence) | All export types |

To activate, open **Help → Licence and activation…** and follow the steps. Product keys are available from the developer (see [Support](#support)).

## System requirements

| Requirement | Detail |
| --- | --- |
| Operating system | Windows 11, 64-bit (tested). Windows 10, 64-bit, has not been tested. |
| Architecture | x64 only |
| Disk space | About 700 MB installed (installer download 325 MiB) |
| Graphics | Tested on an NVIDIA GPU. A GPU with WebGPU or WebGL support is recommended for 3D, catalog render and AI features. Low-end graphics hardware has not been tested. |
| Internet | Not required. Only the optional cloud AI features (Generate with AI and AI redraw in AI Reconstruction) use an online image provider. |
| Input | Mouse and keyboard. Touchscreens have not been tested. |
| Language | English |

## Windows compatibility

| Windows version | Status |
| --- | --- |
| Windows 11 x64 | ✅ Tested |
| Windows 10 x64 | ⚠️ Not tested |
| 32-bit Windows / Windows on ARM | ❌ No build available |

## Installation

### Installer (recommended)

1. Download `MockupStudioPro-Setup-1.1.0.exe` from the [release](https://github.com/rxbytecom/Mockup-Studio-Pro/releases/tag/mockup-studio-pro-v1.1.0).
2. Optional: check its SHA-256 checksum against [SHA256SUMS.txt](SHA256SUMS.txt).
3. Run it. If SmartScreen appears, select **More info → Run anyway** (the build is not code-signed).
4. Choose the installation folder and finish the wizard.

The installer creates desktop and Start menu shortcuts, registers `.msp3d` project files with the app, and adds an uninstaller under **Settings → Apps**.

### Portable

1. Download `MockupStudioPro-Portable-1.1.0.exe`.
2. Put it in a folder you can write to (for example on a USB drive) and run it.

The portable build keeps its settings in a `MockupStudioPro-Data` folder beside the `.exe`.

## How to launch the application

- **Installer build:** Start menu → **Mockup Studio Pro**, or the desktop shortcut, or double-click any `.msp3d` project file.
- **Portable build:** double-click `MockupStudioPro-Portable-1.1.0.exe`.

### Quick start

> 📖 For the full illustrated walkthrough, see the **[tutorial](../../docs/tutorial.md)**.

1. Choose a garment on the welcome screen or in the **Garments** tab.
2. Drag an image from File Explorer onto the shirt.
3. Drag it to move it. Use the handles to resize and rotate.
4. Change colours in the **Colors** tab and the fabric in the **Fabric** tab.
5. Pick a section in the **Design area** bar (Front, Back, sleeves, collar) to edit it. Keys `1`–`4` switch between the 3D, flat layout, side-by-side and stacked views.
6. **Export:** mockup images `Ctrl+E`, print-ready artwork `Ctrl+Shift+E`, complete design package `Ctrl+Alt+E`.

## Required dependencies

None to install separately. The Electron/Chromium runtime, the AI models, the OCR data and the ICC colour profiles are all bundled in the installer and the portable executable.

## Configuration

No configuration files need editing. Settings are changed inside the app (theme, shortcuts, presets, colour profiles). Optional:
- **Generate with AI** and **AI redraw** need your own AI image-provider account, set up in the app (**Set up AI providers…**).
- **Printer ICC profile:** load your printer's profile in the colour-management options for colour-critical CMYK work.

## Troubleshooting

| Problem | Solution |
| --- | --- |
| "Windows protected your PC" when starting | The build is not code-signed. Select **More info → Run anyway**. |
| Antivirus quarantines the file | Check the SHA-256 checksum against [SHA256SUMS.txt](SHA256SUMS.txt). If it matches, restore the file and add an exception. |
| 3D view is blank, slow or black | Update your graphics driver. On laptops, run the app on the dedicated GPU (Windows **Settings → System → Display → Graphics**). |
| AI tools are slow | They fall back to the CPU when WebGPU/WebGL is not available. Update the graphics driver. |
| Exports carry a watermark, or some garments and exports are locked | This is the free version. Activate a licence through **Help → Licence and activation…**. |
| A project did not save after a crash | Reopen the app. Crash recovery offers the autosaved copy. |
| Portable build loses settings | Run it from a folder you can write to, so it can create `MockupStudioPro-Data` beside it. |

More: [docs/troubleshooting.md](../../docs/troubleshooting.md)

## Known limitations

- Garments are digital models, not scans of real clothing. Folds and drape are simulated.
- Panel shapes are verified block patterns, not graded production patterns. Sew a sample before printing a run.
- Mockup reconstruction is an estimate: hidden areas are left empty or filled in by AI, and those areas are marked.
- Print effects are visual approximations, not colour-accurate proofs. There is no spot-colour (Pantone) editing.
- No automatic updates. The interface is in English only.

## Changelog

### 1.1.0 (2026-12-05)

**New**
- **Halftone tool:** original colours or one ink colour, five dot shapes, dot size in mm, angle, PNG or SVG output.

**Improved**
- **AI Mockup-to-Print:** adding a mockup finds the garment and flattens every part without using AI. You choose which parts to **Generate** with your AI image provider, and each result is added as its own design. The touch-up tools are now AI redraw, Restore original, Colour and Erase, with Undo, Redo and Reset reconstruction. A progress window with **Cancel** shows each step.
- **Better extraction:** close-up insets beside the garment are ignored, and fold and shading removal is improved.
- **Send to 3D colour knockout:** remove several colours at once, pick colours from the image, remove soft blends between them, and remove or restore areas by hand. The previews zoom and pan.

**Fixed**
- The AI upscaler no longer runs out of memory on large images.

### 1.0.0 (2026-12-03)

First public release. It includes everything listed under [Main features](#main-features), together with the free and activated editions.

See also [releases/release-notes.md](../../releases/release-notes.md).

## Support

- Website: [www.rxbyte.com](https://www.rxbyte.com)
- E-mail: raymarthernandez08@gmail.com

<sub>Copyright © 2026 Raymart Hernandez. All rights reserved.</sub>
