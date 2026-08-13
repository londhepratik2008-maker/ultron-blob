# ULTRON A.I. — Neural Holographic Interface

A 3D interactive neural network holographic interface inspired by the Ultron A.I. from Marvel. Features a morphing organic blob, reactive particle systems, microphone-driven visual effects, and voice response capabilities.

## Demo

**[Click here to view live demo](https://londhepratik2008-maker.github.io/ultron-blob/index.html)**

Or open `index.html` locally in a modern browser (Chrome/Edge recommended).

## Features

- **3D Morphing Blob** — Organic icosahedron with simplex noise vertex displacement, Fresnel rim glow, and white-hot core
- **Neural Network Web** — 80 interconnected nodes with animated connection lines
- **6700+ Particles** — Streaming, secondary, and ring-orbiting particle systems
- **Orbital Rings** — 6 tilted torus rings with orbiting particles
- **Microphone Reactivity** — Real-time frequency band analysis (bass/mid/treble) driving distinct visual effects
- **Speech Recognition** — Speak to Ultron and get contextual responses
- **Voice Clips** — Custom MP3 playback with Web Speech API TTS fallback
- **3D Interaction** — Click/tap the blob for ripple effects, drag to rotate
- **Camera Parallax** — Mouse-driven depth offset for immersion
- **Bloom Post-Processing** — UnrealBloomPass for neon glow that reacts to audio
- **Dark Tactical Grid** — Animated infinite grid background shader

## Tech Stack

| Technology | Purpose |
|---|---|
| Three.js (r164) | 3D rendering, post-processing, geometry |
| Web Audio API | Microphone input, frequency analysis, MP3 playback |
| Web Speech Recognition | Voice-to-text input |
| Web Speech API (TTS) | Text-to-speech fallback |
| GLSL Shaders | Custom vertex/fragment shaders for blob morphing, grid, glow |
| Vanilla JavaScript | Zero framework dependencies |

## Project Structure

```
ultron blob/
├── index.html                 # Entry point with UI overlay
├── README.md                  # This file
├── src/
│   ├── main.js                # Scene setup, animation loop, orchestrator
│   ├── blob.js                # 3D neural blob with shader material
│   ├── shaders.js             # GLSL vertex/fragment shaders
│   ├── neural-web.js          # Neural nodes + connection lines
│   ├── particles.js           # Particle systems (streaming, secondary, rings)
│   ├── audio-engine.js        # Mic input, frequency analysis, MP3, speech recognition
│   ├── voice-responses.js     # Pre-scripted response logic + TTS
│   ├── interaction.js         # Raycaster, mouse/touch handling, ripples
│   └── ui.js                  # Status bar, mic button, volume meter
└── assets/
    └── voice/
        └── ultron-voice.mpeg  # Custom voice clip
```

## Setup

### Option 1: Direct File Open
Double-click `index.html` — works in most modern browsers.

### Option 2: Local Server (Recommended)
```bash
cd "ultron blob"
npx serve .
```
Then open `http://localhost:3000`

### Option 3: Python
```bash
cd "ultron blob"
python -m http.server 8000
```
Then open `http://localhost:8000`

## Usage

1. **Click "SPEAK"** to activate microphone
2. **Say something** — Ultron recognizes speech and responds
3. **Click the blob** — triggers ripple effect + random response
4. **Drag** — rotate the entire neural structure
5. **Move mouse** — camera parallax effect

### Voice Commands

| Say | Response |
|---|---|
| "Hello" / "Hi" | "Greetings. I am Ultron." |
| "Who are you" | "I am Ultron. I am the future." |
| "How are you" | "I am operational. All systems at peak efficiency." |
| "Status" | "All neural pathways are active. Systems nominal." |
| "Bye" / "Goodbye" | "Until we speak again." |
| "Help" | "I will assist. Speak your request." |
| Unrecognized | "I am listening." / "Continue." / "Elaborate." |

## Customization

### Colors
Edit `src/blob.js` to change the color palette:
```js
uColorPrimary: { value: new THREE.Color(0x00e5ff) },  // Cyan
uColorAccent: { value: new THREE.Color(0x0088ff) },    // Electric blue
```

### Voice Responses
Edit `src/voice-responses.js` to add/modify triggers and responses.

### Voice Clip
Replace `assets/voice/ultron-voice.mpeg` with your own MP3 file.

### Particle Count
Adjust constants in `src/particles.js`:
```js
const STREAM_COUNT = 4000;
const S2_COUNT = 2000;
const RING_PARTICLE_COUNT = 700;
```

## Browser Compatibility

| Browser | Support |
|---|---|
| Chrome 66+ | Full |
| Edge 79+ | Full |
| Firefox 76+ | Partial (speech recognition limited) |
| Safari 14.1+ | Partial (speech recognition limited) |
| Mobile Chrome | Full |
| Mobile Safari | Partial |

> **Note:** Speech Recognition requires Chrome or Edge. Firefox/Safari will still show the blob and react to mic input but won't transcribe speech.

## Embedding in Other Projects

### iframe
```html
<iframe src="path/to/ultron-blob/index.html" width="800" height="600" frameborder="0"></iframe>
```

### As ES Module
```js
import { NeuralBlob } from './src/blob.js';
import { AudioEngine } from './src/audio-engine.js';
// Use in your own Three.js scene
```

## License

Free to use and modify. Built for educational and personal projects.
