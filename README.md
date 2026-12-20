<p align="center"><img src="docs/cover.gif" width="100%" alt="particle Christmas tree assembling from scattered stars"></p>

# hand-tree

> A Christmas tree made of **~21,000 glowing particles** that you build, scatter, spin and recolor **with your bare hands** through the webcam. One HTML file, no build step, no backend: hand tracking runs in the browser and the video never leaves your machine.

![three.js](https://img.shields.io/badge/three.js-r160-0aac23?style=flat-square) ![mediapipe](https://img.shields.io/badge/MediaPipe-Hands-0aac23?style=flat-square) ![status](https://img.shields.io/badge/status-v0.1-0aac23?style=flat-square) ![portfolio](https://img.shields.io/badge/%3EK55-portfolio-39ff88?labelColor=07110a&style=flat-square)

**Live demo:** https://krot55.github.io/hand-tree/ · **Part of:** [KRoT55 portfolio](https://github.com/KRoT55)

---

## 🎯 Goal
"Vibe-coded" gesture toys are all over Instagram right now: someone waves at a webcam and a particle tree assembles on screen. The comment sections are always the same: *"how?"*. This project answers that with a small, readable, single-file version that anyone can open from a link and play with.

## 🧩 Task
- **Input:** live webcam video (or mouse and keyboard without a camera).
- **Output:** a real-time 3D scene that reacts to hand gestures.
- **Success criteria:** works from a plain link (GitHub Pages), no install; gestures feel instant; the scene stays crisp, not blurry, on an ordinary monitor.

## ✋ Controls
| Gesture | Effect |
|---|---|
| ✋ open palm | particles swirl in and build the tree |
| ✊ fist | the tree scatters into stars |
| 🤏 pinch | new garland palette with a sparkle burst |
| ↔ hand left / right | rotate (up / down tilts) |
| 🙌 two hands | zoom: wider apart = closer |

No camera? **Space** builds / scatters, **C** changes the lights, drag to rotate, wheel to zoom.

## 🛠 Implementation
```
webcam ─► MediaPipe HandLandmarker (WASM, GPU) ─► 21 landmarks × up to 2 hands
        ─► gesture rules ─► targets (assemble, rotation, zoom, palette)
        ─► smoothed uniforms ─► three.js vertex shader ─► bloom ─► screen
```
1. **Hand tracking.** MediaPipe `HandLandmarker` in `VIDEO` mode, GPU delegate with CPU fallback. The skeleton is drawn over a mirrored preview.
2. **Gestures** are simple geometry on the landmarks, normalised by hand size (wrist → middle-finger base), so distance from the camera doesn't matter:
   - a finger is *extended* if its tip is ≥ 1.15× farther from the wrist than its middle joint;
   - 4 extended = palm, 0 = fist; thumb–index distance < 0.35 hand sizes = pinch (fires once per pinch, not every frame).
3. **Particles.** Every particle stores two positions: its spot on the tree and a random spot in space. The **vertex shader** blends between them with a per-particle delay and a swirl, so the whole assemble/scatter animation runs on the GPU: one uniform changes, zero buffer uploads per frame.
4. **The tree:** jagged tiers of needles on the cone surface, a spiral garland, ornaments, a five-point star and gold base rings.
5. **Atmosphere:** a full-screen shader sky (gradient, two aurora bands from fbm noise, a warm glow that brightens when the tree is built, vignette, dithering), twinkling stars, falling snow and a snowy ground.

| Part | Particles |
|---|---|
| Needles | 16,000 |
| Garland + ornaments + star | 1,510 |
| Base rings | 3,700 |
| Stars, snow, ground | 12,500 |
| **Total** | **~33,700** in 4 point draw calls + 1 sky quad |

## 🤔 Why this way
- **MediaPipe in the browser, not Python + OpenCV.** No install and no server: the demo is just a link. It also keeps the video private.
- **Animation in the shader, not in JS.** Updating 33k positions on the CPU every frame and re-uploading them would cost far more than changing one uniform.
- **Rule-based gestures, not a trained classifier.** Five gestures are reliable with a few distance checks; a model would add weight and a dataset for no visible gain.
- **Crisp points over soft blobs.** The first version looked blurry. The fix: antialiased hard-edged point cores, bloom only above a high threshold (so only the lights glow), particles kept on the cone surface instead of filling it, and rendering at ≥ 1.5× pixel ratio.
- **Sky colors in sRGB, converted to linear.** Without the conversion the output pass brightened the dark sky into grey fog.

## 🚀 Run locally
Browsers only allow the camera on **https** or **localhost**, so opening the file directly will not work:
```bash
python -m http.server 8080
# open http://localhost:8080
```
On GitHub Pages it works as is.

## 📸 Result
<p align="center"><img src="docs/screenshot.png" width="100%" alt="assembled particle tree under an aurora"></p>

## ⏭ Next steps
- Record a reel straight from the page (`MediaRecorder` on the canvas + webcam preview).
- Two-hand "stretch" to grow the tree, a clap to light it up.
- Other shapes from the same particles: a snowman, the year, your name.

---
Idea: an Instagram reel of a gesture-controlled particle tree. Code written with Claude.
