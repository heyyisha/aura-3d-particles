# AURA - Interactive 3D Particle Gestures

A real-time, interactive 3D particle system that reacts dynamically to hand gestures captured from your webcam. Built in a single self-contained HTML page using **Three.js** and **MediaPipe Hands**.

✨ **[Live Demo](https://heyyisha.github.io/aura-3d-particles/)**

---

## 🚀 Features

- **Real-Time Hand Tracking**: Uses your webcam to track up to two hands simultaneously, identifying 21 skeletal joints.
- **Gesture Control**:
  - **Left Hand**: Controls the overall scale of the particle system (open hand expands, closed fist contracts).
  - **Right Hand**: Controls turbulence and noise dispersion (open hand calms, closed fist intensifies).
- **Dynamic Physics Fields**: Visual glowing cursors follow your hands, applying physical repulsion forces (Left hand) and orbital swirling gravitational forces (Right hand) to the particles.
- **5 Procedural Shape Templates**: Smoothly morphs particle coordinates between mathematical shapes:
  - ❤️ **Heart**: 3D parametric heart surface.
  - 🌸 **Flower**: Golden spiral phyllotaxis rose/dahlia.
  - 🪐 **Saturn**: Central sphere surrounded by a tilted flat dust ring.
  - 🧘 **Buddha Silhouette**: A point cloud generated from overlapping geometric primitives.
  - 🎆 **Fireworks**: A radial burst pattern with exploding spokes.
- **Modern Glassmorphic UI**: Minimalist, semi-transparent controls featuring preset colors, a custom color picker, sensitivity sliders, live hand status meters, and webcam overlay toggles.
- **Pulsing Fallback**: Elegant drift and pulse animations activate automatically if hands leave the frame or camera access is blocked.

---

## 🛠️ Tech Stack

- **Graphics**: [Three.js](https://threejs.org/) (via CDN)
- **Computer Vision**: [MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) (via CDN)
- **Styling**: Vanilla CSS (glassmorphic theme)
- **Typography & Icons**: Google Fonts (Outfit) & Material Symbols

---

## 🧠 How it Works

### 1. Hand Tension Metric
To detect if a hand is open or closed independent of how far it is from the camera, AURA calculates a normalized ratio:
$$\text{Tension} = 1.0 - \left( \frac{\text{Average Fingertip-to-Wrist Distance}}{\text{Palm Width}} \right)$$

This guarantees that whether you stand close to the webcam or far away, a closed fist register as `100% tension` and an open hand as `0% tension`.

### 2. Particle Target Interpolation (LERP)
In every frame of the animation loop (`requestAnimationFrame`), the particles are shifted towards their template targets using linear interpolation combined with physics:
$$P_{new} = P_{old} + (T_{\text{target}} + N_{\text{turbulence}} + F_{\text{hand\_force}} - P_{old}) \times \text{responsiveness}$$

---

## 💻 Running Locally

Since the webcam requires a secure context to run in the browser, you need to host the file on a local server.

1. Clone or download this repository.
2. Open a terminal in the folder and run:
   ```bash
   # Using Python 3
   python -m http.server 8000
   ```
3. Open your browser and navigate to: `http://localhost:8000`.

---

## 📝 License
This project is open-source and available under the [MIT License](LICENSE). Feel free to modify and share!
