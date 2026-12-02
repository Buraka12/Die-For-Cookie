<div align="center">

# 🍪 Die For Cookie

**A 2D pixel-art puzzle-platformer where death is part of the solution.**

[![Play on itch.io](https://img.shields.io/badge/Play%20on-itch.io-FA5C5C?style=for-the-badge&logo=itch.io&logoColor=white)](https://gloryus.itch.io/die-for-cookie)
[![Godot Engine](https://img.shields.io/badge/Godot-4.3-478CBF?style=for-the-badge&logo=godot-engine&logoColor=white)](https://godotengine.org/)
[![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20Windows-lightgrey?style=for-the-badge)](#)

🎮 **[Play Now in Your Browser on itch.io](https://gloryus.itch.io/die-for-cookie)**

</div>

---

## 📖 About the Game

**Die For Cookie** is a 2D pixel-art puzzle-platformer built in **Godot 4.3**. Guide your character through **9 handcrafted levels** filled with deadly traps, lasers, and physics puzzles—all in pursuit of the ultimate prize: **the cookie**.

You start each level with **5 lives**. Whenever you die, you respawn at the latest checkpoint—and **your corpse stays behind** as a physical object in the world. Use your own fallen bodies alongside cubes, mirrors, and switches to weigh down pressure plates, block hazards, and clear a path to the cookie.

---

## ✨ Features

- **💀 Corpse-Based Puzzle Mechanic** — Death isn't just a failure state; up to 5 lives per level let you leave behind physical corpses to help solve puzzles.
- **🧩 Diverse Puzzle Elements** — Pushable/pullable cubes, boulders, pressure plates, interactive buttons, laser launchers, rotatable mirrors, receiver panels, water areas, spikes, and doors.
- **🗺️ 9 Handcrafted Levels** — Progress is automatically saved with an unlockable level selector (`Continue` menu).
- **🎨 Pixel-Art Visuals & 2D Lighting** — Crisp 640×360 pixel-snapped rendering enhanced with normal-mapped sprites and dynamic 2D lights.
- **⚙️ Full Settings Menu** — Rebindable keyboard controls, separate Music & SFX volume sliders, Fullscreen toggle, and MSAA anti-aliasing options (Disabled / 2x / 4x / 8x).

---

## 🎮 Controls

All keyboard controls can be customized in-game under **Settings → Controls**.

| Action | Default Key | Description |
| :--- | :---: | :--- |
| **Move Left / Right** | `A` / `D` | Walk and push/pull grabbed objects |
| **Jump** | `W` | Jump across platforms and hazards |
| **Grab / Interact** | `E` | Hold to push/pull cubes; press to toggle buttons or interact with mirrors |
| **Rotate Mirror** | `Left Click` / `Right Click` | Rotate mirrors while interacting to redirect laser beams |

---

## 🛠️ Running from Source

1. Install **Godot 4.3** (Standard / Forward Plus).
2. Clone this repository:
   ```bash
   git clone https://github.com/Buraka12/Die-For-Cookie.git
   ```
3. Open Godot Engine, click **Import**, and select `project.godot` inside the cloned folder.
4. Press **F5** (or click **Run Project**) to play.

> Export presets are also configured in `export_presets.cfg` for **Windows Desktop** and **Web**.

---

## 📁 Project Structure

```text
Die-For-Cookie/
├── Assets/          # Pixel art sprites, normal maps, fonts, backgrounds, and SFX
├── Builds/          # Exported game builds
├── müzik/           # Background music tracks
├── Scenes/
│   ├── Components/  # Checkpoints, water, spikes/dead areas, grab & interact areas
│   ├── Decor/       # 2D lights and environmental props
│   ├── Player/      # Player, corpse, HUD, pause menu, and death menu
│   ├── Puzzles/     # Cubes, boulders, buttons, pressure plates, lasers, mirrors, doors
│   └── levels/      # 9 playable levels (level_1.tscn – level_9.tscn)
├── Scripts/         # GDScript gameplay, puzzle logic, audio, and save/load systems
├── export_presets.cfg
└── project.godot
```

---

## 🙌 Credits

- **Programming (Scripts):** [Buraka12](https://github.com/Buraka12) & Metehan-07
- **Level Design:** Halimpak
- **Art & Assets:** Metehan-07 & Halimpak
- **Music:** *Osaka* by tubebackr & Tetuano
- **Sound Effects:** [kenney.nl](https://kenney.nl/)

---

<div align="center">

🍪 **Think carefully, sacrifice wisely, and get that cookie!** 🍪  
**[Play on itch.io →](https://gloryus.itch.io/die-for-cookie)**

</div>
