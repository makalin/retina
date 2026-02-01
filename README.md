# RETINA // Visual Cortex for AGI Orchestration

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Status](https://img.shields.io/badge/status-pre--alpha-red.svg)
![Built With](https://img.shields.io/badge/built%20with-Rust%20%2B%20Tauri-orange)

> "The eye alters, alters all." — William Blake

**RETINA** is a high-performance, GPU-accelerated visual interface for orchestrating AGI agents, daily workflows, and project lifecycles. Designed to sit on top of the [SYNAPSE](https://github.com/makalin/SYNAPSE) terminal console, RETINA provides a "God-view" of your digital ecosystem.

It abandons modern "clean" UI trends in favor of a dense, data-rich **Cyberdeck** aesthetic inspired by Amiga OS and industrial control systems.

---

## 📡 Features

### 1. The Constellation View (Project Topology)
RETINA visualizes your GitHub repositories and local projects as a force-directed graph.
- **Gravity Model:** Projects with heavy activity (commits, active AI agents) pull related tasks closer.
- **Visual Status:** - `Idle`: Dimmed, wireframe mesh.
  - `Active`: Solid render, glowing edges.
  - `Critical`: Pulsing red telemetry.

### 2. AGI Telemetry Stream
Direct integration with your local AI agents (Gemini/LLMs).
- Watch "thought loops" in real-time as scrolling hex-dumps or decoded text.
- Intervene in agent loops via visual "Override" switches.

### 3. Retro-Industrial UX
- **No Tailwind.** Pure, handcrafted CSS/SCSS with focus on layout engines and CSS Grid.
- **CRT Shader Pipeline:** Optional post-processing for scanlines, chromatic aberration, and screen curvature.
- **Keyboard First:** Fully navigable via Vim-style bindings (H/J/K/L).

---

## 🛠 Architecture

RETINA runs as a lightweight native binary using **Tauri**.


```

[ RETINA GUI (Tauri/WGPU) ]
│
▼
[ IPC / WebSocket Bridge ]
│
▼
[ SYNAPSE CORE (Rust) ] ◄───► [ Local LLMs (Gemini/Ollama) ]
│
▼
[ File System / GitHub API ]

```

## 🚀 Installation

Ensure you have Rust and Cargo installed on your machine.

```bash
# Clone the repository
git clone [https://github.com/makalin/retina.git](https://github.com/makalin/retina.git)

# Navigate to directory
cd retina

# Install dependencies (npm/pnpm/yarn)
npm install

# Run in development mode
cargo tauri dev

```

## ⌨️ Controls

| Key | Action |
| --- | --- |
| `Space` | Pause/Resume Telemetry Stream |
| `Tab` | Cycle Active Project Nodes |
| `/` | Open Command Palette (CLI Overlay) |
| `H/J/K/L` | Pan Camera / Navigate Grid |
| `ESC` | Emergency Halt (Kill all Agents) |

## 🎨 Styling Philosophy

We strictly adhere to a **"Digital Brutalism"** design language:

* **Fonts:** Terminus, IBM Plex Mono, or custom bitmap fonts.
* **Colors:** High contrast monochrome (Amber/Green) or 16-color CGA palettes.
* **Borders:** 1px solid lines. No drop shadows. No rounded corners (unless CRT curvature is enabled).

## 🗺️ Roadmap

* [ ] **Phase 1:** Core graph rendering with WGPU.
* [ ] **Phase 2:** SYNAPSE IPC bridge for reading agent logs.
* [ ] **Phase 3:** "Daily Ritual" module (Task orbits).
* [ ] **Phase 4:** Voice input integration (Audio reactive UI).

## 👤 Author

**Mehmet T. AKALIN**

* GitHub: [@makalin](https://github.com/makalin)
* Web: [dv.com.tr](https://dv.com.tr)
* Organization: [Digital Vision](https://www.google.com/search?q=https://github.com/Dijital-Vizyon)

---

*Est. 2026. Built in Istanbul.*
