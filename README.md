# NOVA 3D AI Studio

Windows desktop application for image-to-3D workflows using a local TripoSR engine.

## Project status

This repository is the project/update source of truth. The user's local TripoSR checkout, model weights, Python virtual environments and generated assets are intentionally not stored here.

## Local environment (developer machine)

- Windows
- Python 3.10.11 for the TripoSR engine
- NVIDIA GTX 1650 (4 GB VRAM)
- Project root: `C:\Users\LONELY\Desktop\NOVA_3D_AI`
- TripoSR: `engine\TripoSR`
- Engine venv: `engine310-venv`
- TripoSR was successfully tested using CUDA and `--mc-resolution 128`.
- A Windows-compatible marching-cubes workaround using scikit-image was applied to the local TripoSR checkout.

## Repository policy

Do not commit:
- API keys, passwords, access tokens, private credentials
- Python virtual environments, model weights, caches
- Generated user models or personal assets
- Large engine checkout unless explicitly reviewed

Keep local configuration in ignored files. Use environment variables or a local config file for secrets.

## Releases and updater

Releases should contain signed/verified update artifacts and a SHA-256 manifest. The desktop updater must:
1. Check a configured HTTPS release manifest.
2. Validate version, asset URL and SHA-256 before applying.
3. Back up files that will be replaced.
4. Apply updates using a separate updater process after the main app exits.
5. Roll back on failure.
6. Never overwrite user assets, TripoSR weights, or virtual environments.

The update manifest endpoint is not yet configured. Do not claim in-app updates are live until a release asset and manifest are published and tested.

## Development

See `docs/ROADMAP.md` and `docs/ARCHITECTURE.md`.
