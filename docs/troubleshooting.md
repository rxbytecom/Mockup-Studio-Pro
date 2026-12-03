# Troubleshooting

## Download and installation

| Problem | Solution |
| --- | --- |
| *"Windows protected your PC"* (SmartScreen) | The applications are not code-signed. Select **More info → Run anyway**. Check the checksum first if you want to be sure the file is genuine. |
| The browser blocks or warns about the download | Choose **Keep** (Edge: **⋯ → Keep → Show more → Keep anyway**). Large unsigned executables are often flagged only because few people have downloaded them. |
| The antivirus program quarantines the file | Compare the SHA-256 checksum (see the [installation guide](installation-guide.md)). If it matches, restore the file and add an exception. |
| The installer says it is damaged, or won't start | The download is incomplete. Download it again and check the checksum. |
| "This app can't run on your PC" | The builds are 64-bit (x64) only. 32-bit Windows and Windows on ARM are not supported. |
| Installation fails with an access error | Run the installer again and accept the User Account Control prompt, or choose a folder you can write to. |

## Starting and running

| Problem | Solution |
| --- | --- |
| Nothing happens after double-clicking | Wait a few seconds: large applications, and portable builds especially, take time on first start. Check Task Manager for an existing instance. |
| Blank window or black 3D view | Update the graphics driver. On laptops with two GPUs, set the app to **High performance** in **Settings → System → Display → Graphics**. |
| Very slow AI features | They run on the GPU when WebGPU/WebGL is available, otherwise on the CPU. Update the graphics driver and close other GPU-heavy programs. |
| Portable build forgets settings | Run it from a folder you can write to, not from inside a ZIP file or a protected system folder. |

## Mockup Studio Pro

| Problem | Solution |
| --- | --- |
| Exports have a "FREE VERSION" watermark | Expected in the free version. Activate through **Help → Licence and activation…**. |
| Garment edits are refused, or the export option is locked (PRO chip) | The free version edits the Basic T-Shirt and exports mockups only. Activate a licence to unlock everything. |
| `.msp3d` files don't open with a double-click | Only the installer registers the file type. Reinstall with the installer, or open projects from inside the app. |
| The app closed unexpectedly | Restart it. Crash recovery offers the autosaved project. |
| "Production-ready" is not shown, or print export is blocked | The pre-export check or pattern audit found a problem. Open the check results and apply the suggested fixes. |

## Still stuck?

Contact support and include the application name, the version (from **Help → About** or `version.txt`), your Windows version, and the exact error message or a screenshot.

- E-mail: raymarthernandez08@gmail.com
- Website: [www.rxbyte.com](https://www.rxbyte.com)
