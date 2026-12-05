# Application Guide

An overview of the applications in this repository, and of how new applications and versions are added.

## Applications

| Application | Folder | Latest version | Release tag |
| --- | --- | --- | --- |
| Mockup Studio Pro | [`applications/mockup-studio-pro`](../applications/mockup-studio-pro/) | 1.1.0 | `mockup-studio-pro-v1.1.0` |

### Mockup Studio Pro

A 2D and 3D apparel mockup and garment design studio. Choose a garment, add artwork and text, adjust colours, fabrics and washes, check the design in 3D, then export mockups or print-ready production files. Full documentation: [applications/mockup-studio-pro/README.md](../applications/mockup-studio-pro/README.md).

## What each application folder contains

| File | Purpose |
| --- | --- |
| `README.md` | Overview, features, requirements, installation, launch, troubleshooting, changelog |
| `version.txt` | Current version, release tag, build date and release file sizes |
| `SHA256SUMS.txt` | Checksums of the files attached to the current release |
| `assets/` | Icon and branding used in the documentation |

The executables are attached to GitHub Releases, not committed to the repository. GitHub limits files in a repository to 100 MB, and releases keep each version's files together.

## Adding a new version (maintainers)

1. Build the new version and confirm the version in the file properties of the `.exe` (**Properties → Details → Product version**).
2. Calculate checksums: `Get-FileHash <file> -Algorithm SHA256`.
3. Update the application's `version.txt`, `SHA256SUMS.txt` and README changelog, then the application table in the main `README.md`, `releases/release-notes.md` and `CHANGELOG.md`.
4. Commit the documentation changes.
5. Create a release tagged `<application>-v<version>`, attach only the compiled installer and portable executables, and paste the release notes.
6. Leave earlier releases in place for reference.

## Adding a new application (maintainers)

1. Create `applications/<application-name>/` with `README.md`, `version.txt`, `SHA256SUMS.txt` and `assets/`.
2. Add a row to the application tables in the main `README.md`, in this guide and in `releases/release-notes.md`.
3. Publish its first release as described above.

## Distribution policy

- Only compiled applications, their runtime files, documentation and branding assets are distributed.
- No source code, project files, debug symbols, credentials, signing keys or internal tools are committed or attached to releases. The `.gitignore` blocks these file types.
