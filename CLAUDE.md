# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-file interactive web app ("Cat's Cradle Hands") that uses MediaPipe Hands for webcam hand tracking and p5.js for rendering. When both hands are detected, animated neon "strings" are drawn between matching fingertips of the left and right hands.

Everything — HTML, CSS, and JavaScript — lives in `index.html`. There is no build step, no package manager, no linter, and no test suite. Dependencies (p5.js 1.9.4 and `@mediapipe/hands`) are loaded from the jsDelivr CDN at runtime, so the app needs internet access to work.

## Running the App

Serve the file over HTTP and open it in a browser — camera access (`getUserMedia`) requires a secure context, so use `localhost` (or HTTPS), not a `file://` URL:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Verification is manual: grant camera permission and check that the HUD status moves from "Booting" → "Searching" → "Tracking" as hands enter the frame.

## Architecture

The script in `index.html` has two loops that communicate through a shared `state` object:

1. **Detection loop** (`startTracking` → `detect`): a `requestAnimationFrame` loop that feeds video frames to MediaPipe Hands. A `state.processing` flag prevents overlapping `hands.send()` calls. Results arrive in `handleResults`, which projects landmarks to screen space and writes `state.hands` / `state.handsByLabel`.

2. **Render loop** (p5.js global-mode `draw`): reads `state` each frame and draws the ambient grid, fingertip strings, hand skeletons, and landmark dots. Drawing uses raw canvas 2D calls via p5's `drawingContext` (for gradients, shadows/glow) mixed with p5 helpers (`lerp`, `map`, `sin`, `frameCount`). p5 is used in global mode: `setup`, `draw`, and `windowResized` are global functions picked up automatically.

Key details to preserve when modifying:

- **Mirroring**: the video element is flipped with CSS `transform: scaleX(-1)` (selfie view), and `mirroredPoint` flips landmark x-coordinates (`1 - landmark.x`) to match. Both must stay in sync or overlays will not line up with the camera image.
- **Smoothing**: `springPoint` applies spring physics (stiffness/damping) per landmark, keyed by `"<label>-<index>"` in `state.smoothPoints`. Stale keys are pruned in `handleResults` when a hand disappears.
- **Hand labeling**: `assignHandLabels` trusts MediaPipe's handedness labels first, then falls back to assigning Left/Right by average fingertip x-position. Strings only draw when both `handsByLabel.Left` and `handsByLabel.Right` exist.
- **Strings**: `state.strings` holds per-fingertip animation state (`energy`, `previousDistance`) that makes strings react to stretch speed; one entry per fingertip index in `FINGERTIPS` (`[4, 8, 12, 16, 20]`, MediaPipe's thumb-to-pinky tip indices).
- **HUD status**: all user-facing status text goes through `setStatus(mode, detail)`, which updates the `#status-mode` / `#status-detail` elements.
