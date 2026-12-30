# APEX VELOCITY

A self-contained, browser-based 3D arcade car racing game built with **Three.js**, **PBR materials**, **Web Audio synthesis**, and **PeerJS (WebRTC) Room Multiplayer** — no build step, no npm, and no backend server required.

## Play

Open `index.html` directly in any modern browser, or host it via **GitHub Pages** for instant access on desktop and mobile.

## Features

- **Main Menu & Live 3D Showroom**: Tabbed **PLAY**, **CARS**, **TRACKS**, and **MULTIPLAYER** interface floating over an orbiting spotlight showroom.
- **4 Selectable Cars** *(real physics differences)*:
  - **APEX GT-R** — Balanced Hypercar
  - **VIPER V10** — Top Speed Muscle
  - **PHANTOM RS** — Cornering Weapon
  - **NOVA X9** — Nitro Prototype
- **3 Selectable Circuits**:
  - **Nightfall Circuit** — Balanced twilight Grand Prix
  - **Solar Canyon** — High-speed desert sunset sweepers
  - **Glacier Apex** — Technical alpine hairpins
- **Room-Based Multiplayer (Up to 6 Players)**:
  - Create or join rooms with a **4-digit Room Code** using PeerJS/WebRTC (works on Wi-Fi and mobile data, no IP entry needed).
  - Live Room Lobby with driver names, car colors, synced track selection, and AI fill for open slots up to 6 racers.
- **Visuals & Effects**:
  - Sculpted procedural GT3/Hypercar models with spinning/steering wheels, brake discs & calipers, LED headlights, OLED brake light bar, and exhaust nitro flames.
  - PBR clearcoat paint (`MeshPhysicalMaterial`), carbon-fiber weave, asphalt roughness/bump maps, and real-time `PMREMGenerator` (`RoomEnvironment`) reflections.
  - Dynamic player-following `2048×2048` `PCFSoftShadowMap` soft shadows + baked road lightmap/AO and contact shadows.
  - Volumetric billowing drift smoke, hot amber drift sparks, continuous dual skid marks, dynamic FOV widening, camera drift swing, and speed lines.
- **Procedural Audio (Web Audio API)**:
  - Synthesized layered engine with automatic 6-speed gear shifts, tire screech, nitro whoosh, barrier impacts, countdown beeps, lap chimes, and looping synthwave bassline (with mute toggle).
- **HUD & Always-Visible Mobile Controls**:
  - Animated SVG speedometer, RPM bar, gear indicator, nitro meter, live race position, lap timer, best lap, drift score/nitro bonus indicator, and live minimap.
  - Glowing double-ring cyan circular controls (**Left**, **Right**, **Brake**, **Accelerate**, **N2O Boost**) visible on both mobile and desktop, with a top-right toggle button (`📱`) for keyboard-only play.

## Controls

| Action | Keyboard | Mobile / Touch |
| :--- | :--- | :--- |
| Accelerate | `W` or `↑` | Gas pedal (bottom-right) |
| Brake / Reverse | `S` or `↓` | Brake pedal (bottom-right) |
| Steer Left / Right | `A` / `D` or `←` / `→` | Left / Right arrow buttons (bottom-left) |
| Handbrake / Drift | `Space` | — |
| Nitro Boost | `Shift` | N2O bottle button (bottom-right) |
| Reset to Track | `R` | — |
| Pause / Resume | `Esc` or `P` | Pause button (top-right) |
| Mute / Unmute Audio | `M` | Speaker button (top-right) |

Standard **Gamepad API** controllers are also supported.

## Tech Stack

- **Three.js `0.164.1`** (loaded via ES module import map from jsDelivr)
- **PeerJS `1.5.4`** (WebRTC peer-to-peer multiplayer room signaling)
- **Web Audio API** (100% procedural sound effects & music)
- **HTML5 Canvas & SVG** (HUD, speedometer, minimap, procedural PBR textures, speed lines)

## Project Structure

```text
apex-velocity/
├── index.html   # Complete self-contained game (HTML, CSS, Three.js, Audio, Net)
└── README.md    # Documentation
```

## Publishing on GitHub Pages

1. Create a new public repository on GitHub (for example, `apex-velocity`).
2. Upload both `index.html` and `README.md` to the root of the repository.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **main** and **/ (root)**, then click **Save**.
5. Wait ~1 minute for GitHub to build, then open your live URL:
   `https://<your-username>.github.io/apex-velocity/`

## License

Free to use, modify, and share.
