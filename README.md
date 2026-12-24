<div align="center">

# Snap Studio — Disappear on a Finger Snap

**A real-time Thanos-style particle disintegration effect triggered by a finger snap, built for Google Meet, Microsoft Teams, and Zoom.**

Runs right in your browser with **zero installs** — just double-click `run.bat` on Windows (or `./run.sh` on macOS/Linux) and vanish on command.

<br />

![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=000)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=fff)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=fff)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=fff)
![Google Meet](https://img.shields.io/badge/Google%20Meet-00897B?style=for-the-badge&logo=googlemeet&logoColor=fff)
![OBS Studio](https://img.shields.io/badge/OBS%20Virtual%20Cam-302E31?style=for-the-badge&logo=obsstudio&logoColor=fff)
![Zero Installs](https://img.shields.io/badge/Zero%20Installs-10B981?style=for-the-badge)

</div>

---

## Features

- **Dual Snap Detection**
  - **Microphone Audio Snap (`M`)** — Listens for sharp high-frequency finger-snap transients (1.6–6.5 kHz) with a live sensitivity meter and threshold marker.
  - **Hand Gesture Snap** — Optional MediaPipe hand tracking that detects your thumb and middle finger closing and popping apart.
  - **Manual Trigger (`Space`)** — Snap or reappear anytime with a single key or button click.
- **Clean Background Plate (`B`)** — 3-second countdown captures your empty room so you disintegrate into your *real* background.
- **Particle Styles**
  - **Ash Dust** — Warm muted ash particles sweeping upward with curl turbulence.
  - **Ember** — Glowing amber/gold leading edge with flying sparks.
  - **Crisp** — Original pixel colors drifting directly off your silhouette.
- **Auto-Reappear** — Optionally reform back into the call after a configurable delay.
- **Clean Feed Mode (`H`)** — Hides all buttons and panels for a full-bleed 16:9 stream ready for OBS Virtual Camera.
- **Built-in Demo Mode** — Preview the effect immediately without granting camera permissions.
- **Synthesized Sound Effects** — Crisp snap pop and dusty wind sweep generated via Web Audio API (toggleable).

## Quick Start

### Windows (One-Click)
1. Download or clone this repository.
2. Double-click **`run.bat`**.
3. It automatically starts a local server (using Python, `py`, or Node.js) and opens `http://localhost:8080` in your browser.

### macOS / Linux
```bash
chmod +x run.sh
./run.sh
```

### Manual
```bash
python3 -m http.server 8080
```
Then open `http://localhost:8080` in **Chrome** or **Edge**.

*(A local `localhost` server is required so your browser allows webcam and microphone access.)*

## How to Use in Google Meet

You can send Snap Studio straight into Google Meet (or Teams / Zoom) using **OBS Studio**'s free Virtual Camera.

### Step 1: Prep Snap Studio
1. Launch Snap Studio using **`run.bat`** (or `./run.sh`).
2. Click **Start Camera** and allow webcam access.
3. Click **Capture BG** (or press **`B`**) and step out of frame during the 3-second countdown so it saves your empty room background.
4. Click **Mic Off → Mic On** to enable finger-snap sound detection *(and optionally turn on **Hand gesture snap** in the right panel)*.
5. Press **`H`** to enter **Clean Feed** mode (hides all controls and sidebars).
   - *Tip:* Press **`F11`** in Chrome/Edge to hide the address bar too.

### Step 2: Set Up OBS Virtual Camera
1. Install **OBS Studio** (free): https://obsproject.com
2. Open OBS Studio. Under **Sources**, click **`+` → Window Capture**.
3. Select the browser window running **Snap — Disintegrate & Vanish**.
   - *Black screen fix:* Inside the Window Capture properties, change **Capture Method** to **Windows 10 (1903 and up)**.
4. Fit the video to the canvas: right-click the source → **Transform → Fit to Screen** (or press **`Ctrl + F`**).
   - *To crop browser tabs/borders:* hold **`Alt`** and drag the red edges inward.
5. Under **Controls** (bottom-right), click **Start Virtual Camera**.

### Step 3: Select OBS Virtual Camera in Google Meet
1. Open Google Meet in a **separate** browser window.
   - *Important:* Keep the Snap Studio window **open** (do not minimize it), or Chrome may pause the video animation.
2. **Before joining** (or during the call), click **⋮ (More options) → Settings → Video**.
   - Or during the call, click the **`^`** arrow next to the **Camera** button.
3. Set **Camera** to **OBS Virtual Camera**.
4. Keep your **Microphone** set to your normal mic.

### Step 4: Snap & Vanish
Snap your fingers (or click Snap Studio and press **`Space`**). Everyone in the Google Meet call will see you turn into dust into your empty room—snap again to reappear!

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Space` | Snap / Reappear |
| `B` | Capture clean background (3s countdown) |
| `M` | Toggle microphone finger-snap detection |
| `H` | Toggle Clean Feed mode (for OBS) |
| `C` | Toggle control panel |

## Troubleshooting

- **Google Meet can't access my webcam while Snap Studio is open:** Normal—only one app can hold your physical webcam at a time. Make sure Google Meet is set to **OBS Virtual Camera**, not your real webcam.
- **Black preview in OBS Window Capture:** Switch **Capture Method** to **Windows 10 (1903 and up)** or turn off Hardware Acceleration in Chrome/Edge.
- **Animation freezes when I switch to Google Meet:** Don't minimize the Snap Studio window. Keep it open behind Google Meet or on another monitor/split screen.
- **Mic snap triggers too easily (or not at all):** Adjust the **Mic sensitivity** slider in the control panel while watching the live threshold notch at the bottom of the preview.

## Project Structure

```text
snap-disappear/
├── index.html   # Layout, controls, HUD, and shortcuts
├── style.css    # Dark studio UI and Clean Feed styling
├── app.js       # Particle engine, MediaPipe tracking, Web Audio snap detection
├── run.bat      # One-click Windows launcher
├── run.sh       # One-click macOS/Linux launcher
└── README.md    # Documentation and Google Meet setup guide
```

## Tech Stack

- Vanilla **HTML / CSS / JavaScript**
- **Canvas 2D** for real-time pixel particle disintegration & reformation
- **Web Audio API** for finger-snap transient detection & synthesized SFX
- **MediaPipe Tasks Vision** for selfie segmentation and optional hand-gesture tracking

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
