# VIRALCUT v2.0 (OP01)

AI-powered automated video clipping and editing pipeline that converts long-form YouTube and TikTok videos into viral short-form 9:16 clips with CapCut draft export support.

## Key Features

- **Studio Player & Safe Zone Cropper:** Real-time interactive 9:16 mobile preview canvas for framing and safe-zone alignment.
- **Automated Short-Form Clipping:** Extracts high-engagement highlights from long-form videos using FastAPI backend processing.
- **CapCut Draft Export:** Generates ready-to-edit CapCut draft projects alongside rendered clips.
- **Containerized Stack:** Next.js 14 frontend, FastAPI backend, and Docker Compose setup.

## Tech Stack

- **Frontend:** Next.js 14, TypeScript
- **Backend:** Python, FastAPI
- **Media & DevOps:** FFmpeg, Docker

## Getting Started

```bash
docker compose up -d --build
```

Or run backend and frontend separately using the setup in `backend/` and `src/`.
