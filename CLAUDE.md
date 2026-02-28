# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**LearnSpace** is a Mistral AI Hackathon project — a browser-based virtual robotics assembly lab where users assemble a line-following robot using hand gestures (MediaPipe) guided by an AI instructor (Mistral AI). The full spec is in `PRD.md`.

## Development Commands

All commands run from the `learnspace/` directory:

```bash
cd learnspace
npm run dev      # Start dev server (http://localhost:3000)
npm run build    # Production build
npm run start    # Start production server
npm run lint     # ESLint (next/core-web-vitals + typescript)
```

## Tech Stack

- **Framework:** Next.js 16 (App Router) with TypeScript, React 19, React Compiler enabled
- **Styling:** Tailwind CSS 4 (via PostCSS)
- **3D:** Three.js + @react-three/fiber + @react-three/drei (procedural geometry, no .glb models)
- **Hand Tracking:** MediaPipe Hands via CDN (`@mediapipe/tasks-vision`)
- **Animation:** GSAP
- **State:** Zustand
- **AI:** Mistral AI SDK (`@mistralai/mistralai`) — **all AI must use Mistral exclusively, no other providers**
- **Deploy:** Vercel

## Architecture

The app lives in `learnspace/src/` with path alias `@/*` → `./src/*`.

### Key Layers

- **`app/`** — Next.js App Router pages and API routes
  - `api/chat/route.ts` — Mistral chat + function calling endpoint (AI tutor)
  - `api/vision/route.ts` — Mistral multimodal vision endpoint (camera component identification)
- **`components/three/`** — React Three Fiber 3D scene components (workbench, electronic components, wires, particles, hand skeleton)
- **`components/ui/`** — 2D overlay UI (chat panel, step progress, quiz, camera preview)
- **`components/hand/`** — MediaPipe hand tracking pipeline: `HandTracker.ts` (init + frame loop) → `GestureDetector.ts` (gesture recognition) → `HandTo3D.ts` (2D→3D coordinate conversion)
- **`lib/`** — Shared logic: Mistral client (`mistral.ts`), Zustand store (`store.ts`), circuit validation engine (`circuit-validator.ts`), component definitions (`components-data.ts`), 8-step assembly challenge (`assembly-steps.ts`)

### Core Data Flow

1. MediaPipe detects hand landmarks → gesture detected (pinch/grab/release/point/wave)
2. Gesture + raycasting drives component grab/place and wire drawing in the 3D scene
3. Every placement/wiring event triggers client-side circuit validation (`circuit-validator.ts`)
4. Events + validation results are sent to `/api/chat` → Mistral responds with teaching text + function calls
5. Function calls (`highlight_component`, `trigger_animation`, `show_wiring_hint`, etc.) execute back in the 3D scene

### Mistral AI Integration

- **Model:** `mistral-large-latest` for chat (function calling), vision (multimodal), and structured JSON output
- **AI Character:** "Professor Spark" — concise robotics instructor (2-3 sentences, safety-first)
- **6 tool functions** the AI can call to interact with the 3D scene: `validate_circuit`, `highlight_component`, `trigger_animation`, `show_wiring_hint`, `generate_quiz`, `show_datasheet`
- API key via env var `MISTRAL_API_KEY` (store in `.env.local`)

## Design Constraints

- **Procedural geometry only** — use `BoxGeometry`/`CylinderGeometry`, no external 3D model files
- **Performance budget:** <50K polygons, 12 tube segments per wire, cap 200 particles, `React.memo` on static 3D components
- **Mouse fallback required** — if no camera/MediaPipe, fall back to click-and-drag controls
- **Dark technical aesthetic** — accent: `#00D4FF`, error: `#FF4444`, success: `#00FF88`, warning: `#FFB800`, background gradient: `#1a1a2e → #16213e`
- **AI rate limiting** — debounce Mistral requests to max 1 per 2 seconds; never block interaction on API failure
