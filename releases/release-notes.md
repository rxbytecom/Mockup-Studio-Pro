# Release Notes

Releases for every application in this repository, newest first. Each application has its own release series, tagged `<application>-v<version>`.

| Application | Latest release | Date |
| --- | --- | --- |
| Mockup Studio Pro | **`mockup-studio-pro-v1.1.0`** (latest) | 2026-12-05 |

---

## Mockup Studio Pro 1.1.0

**Tag:** `mockup-studio-pro-v1.1.0` · **Date:** 2026-12-05 · **Platform:** Windows x64

### New
- **Halftone tool:** turn any image layer into halftone dots in its original colours or one ink colour. Five dot shapes (round, square, diamond, ellipse, line), dot size in mm with LPI, angle, smallest and largest dot, brightness and contrast, and PNG or SVG output.

### Improved
- **AI Mockup-to-Print:** adding a mockup finds the garment and flattens every part (front, back, sleeves, collar, bands) without using AI. Tick the parts you want and **Generate** them with your AI image provider (default: Magnific Nano Banana Pro); each result is added as its own design. The touch-up tools are now AI redraw, Restore original, Colour and Erase, with Undo, Redo and Reset reconstruction. A progress window with **Cancel** shows each step.
- **Better extraction:** close-up insets beside the garment are ignored, and fold and shading removal is improved.
- **Send to 3D colour knockout:** several colours at once, colours picked from the image, removal of soft blends between them, click or brush remove and restore, and zoom and pan in both previews.

### Fixed
- The AI upscaler no longer runs out of memory on large images.

### Notes
- Generate with AI and AI redraw are optional cloud features. They need an account with an AI image provider and use its credits. Everything else works offline.
- The builds are not code-signed. Windows SmartScreen shows a warning on first run (**More info → Run anyway**).
- Install over 1.0.0 to update. Projects and settings are kept.

### Downloads

| File | Type | Size | SHA-256 |
| --- | --- | --- | --- |
| `MockupStudioPro-Setup-1.1.0.exe` | Installer | 340,668,238 bytes | `52616a4a7155a777b36a6d4d48cf573f5c591ba12f3ba7cf01161997a759983d` |
| `MockupStudioPro-Portable-1.1.0.exe` | Portable | 325,631,785 bytes | `6308b5a0ee9da7f3fed548e31956776426c9a8f4e5abc3544973119196e8cd5b` |

---

## Mockup Studio Pro 1.0.0

**Tag:** `mockup-studio-pro-v1.0.0` · **Date:** 2026-12-03 · **Platform:** Windows x64

First public release of Mockup Studio Pro, a 2D and 3D apparel mockup and garment design studio that works fully offline.

### Highlights
- 23 garment templates, custom garments, pockets and neck labels
- 2D editor and real-time 3D preview that share one renderer
- Offline AI tools: background removal, upscaling, vectorising, and AI Mockup-to-Print reconstruction
- Fabrics, print looks, washes, fabric gradients and scene lighting
- Mockup images, catalog renders, photo mockups and 360° MP4 video
- Print-ready PNG, TIFF, PDF, SVG, PSD and DXF at exact sizes, with ICC CMYK colour management
- Production layout, tech pack PDF, cutting-pattern audit and complete design package
- Free version (watermarked, Basic T-Shirt, mockup export) and activated licence

### Downloads

| File | Type | Size | SHA-256 |
| --- | --- | --- | --- |
| `MockupStudioPro-Setup-1.0.0.exe` | Installer | 340,654,713 bytes | `364f6ebafb2585a33133a60edd4e37835507fa0545537e0885ae219c87761144` |
| `MockupStudioPro-Portable-1.0.0.exe` | Portable | 325,620,029 bytes | `4539c7057aaa7c3d6d9faadb737712ed694fbcca25c672cb231d440785c92379` |

### Notes
- The builds are not code-signed. Windows SmartScreen shows a warning on first run (**More info → Run anyway**).
- Tested on Windows 11 x64. Windows 10 has not been tested.
