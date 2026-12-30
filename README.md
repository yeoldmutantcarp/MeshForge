# MeshForge AI

MeshForge is a browser-based image-to-3D workspace powered by the official [Microsoft TRELLIS.2 Hugging Face Space](https://huggingface.co/spaces/microsoft/TRELLIS.2).

## Features
- Single-image to textured 3D GLB generation
- Interactive orbit / zoom preview
- Geometry resolution, mesh decimation and texture-size controls
- Advanced sampling controls and reproducible seeds
- Local GLB download
- Static GitHub Pages deployment (no paid hosting backend)

## Deploy
This repository deploys automatically with GitHub Actions when changes are pushed to `main`.

Enable Pages in **Settings → Pages → Build and deployment → Source: GitHub Actions**.

Your site will be available at:
`https://yeoldmutantcarp.github.io/MeshForge/`

## Hugging Face connection
1. Create a Hugging Face account and make a user access token at https://huggingface.co/settings/tokens.
2. Open MeshForge and choose the settings gear.
3. Paste your token and save it. The app keeps it in your browser only; it is not stored in this repository.
4. The token is sent to Hugging Face as `X-HF-Authorization` when calling the Space.

The official TRELLIS.2 Space currently uses ZeroGPU. Hugging Face may require an authenticated token and can enforce queue limits, cooldowns, or availability restrictions. Generation can take several minutes. MeshForge does not provide GPU compute itself.

## Important
- This is a client-side static app. Never commit an access token to GitHub or put it in source code.
- Images are uploaded to the Hugging Face Space for processing. Do not upload sensitive or private images.
- Generated geometry is an AI estimate from one view; unseen sides and fine details may differ from the real object.
- The official TRELLIS.2 model and Space have their own license and usage terms. Check them before commercial use: https://huggingface.co/spaces/microsoft/TRELLIS.2

## Tech
Vanilla HTML/CSS/JavaScript · Google model-viewer · Hugging Face Gradio API · Microsoft TRELLIS.2
