# Dungeon Action Game

A 2D action-adventure game prototype built with **Phaser 4**, **TypeScript**, and **Vite**. Fight through dangerous dungeon rooms, choose upgrades, master your combat abilities, and face a multi-phase boss.

> **Project name:** Replace “Dungeon Action Game” with your final game title if it has a different name.

## Overview

This project is a side-scrolling, pixel-art-inspired dungeon combat game. Players choose a fighter and progress through a sequence of combat rooms, using movement, attacks, dodges, parries, ranged weapons, and healing items to survive.

The game also includes a training area where players can practice and learn the controls.

## Features

- **Playable characters:** Knight, Samurai, and Warrior.
- **Combat system:** Melee attacks, combos, rolling, parrying, ranged attacks, and a special attack.
- **Stamina system:** Actions such as running, attacking, rolling, and parrying use stamina.
- **Healing:** Limited healing flasks, with additional healing opportunities during a run.
- **Enemy variety:** Includes melee fighters, archers, flying enemies, explosive enemies, and other specialized opponents.
- **Room progression:** Explore a sequence of combat rooms before reaching the boss.
- **Procedural room variation:** Combat rooms can be generated with randomized layouts.
- **Upgrade choices:** Break the rune stone after a combat room and choose one of three upgrades.
- **Boss encounter:** A boss with multiple phases as its health decreases.
- **Training room:** Practice combat and movement using in-game instructions.
- **Keyboard and controller support:** Controls can be configured in the game settings.
- **Pixel-art-inspired presentation:** Dungeon environments, character animations, enemies, HUD elements, and visual effects.

## Technology Stack

- [Phaser 4](https://phaser.io/) — 2D game framework.
- [TypeScript](https://www.typescriptlang.org/) — game logic and type safety.
- [Vite](https://vite.dev/) — development server and build tool.
- HTML5 and CSS — application entry point and styling.

## Getting Started

### Prerequisites

Install the following before running the project:

- [Node.js](https://nodejs.org/) (which includes npm).
- Git (optional, for cloning the repository).

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
   ```

2. Open the project directory. In this project, the application files are inside `game/`:

   ```bash
   cd YOUR-REPOSITORY/game
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL printed in the terminal (Vite usually provides a URL such as `http://localhost:5173`).

### Production Build

To type-check and build the game for production:

```bash
npm run build
```

To preview the production build locally:

```bash
npm run preview
```

## Default Keyboard Controls

The default keyboard bindings are:

| Action | Key |
|---|---|
| Move | `A` / `D` or `←` / `→` |
| Move up / down | `W` / `S` or `↑` / `↓` |
| Jump | `Space` |
| Run | `Left Shift` |
| Attack | `J` |
| Roll / Dodge | `K` |
| Parry | `L` |
| Heal | `H` |
| Shoot | `I` |
| Special attack | `U` |
| Menu navigation | Arrow keys or `W` / `A` / `S` / `D` |
| Select / Confirm | `Enter` or `Space` |
| Back | `Esc` |

**Note:** The game includes a controls/settings screen. Check it in-game to view or change the current bindings. A compatible game controller is also supported.

## Project Structure

```text
game/
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.json
├── vite.config.ts
├── public/
│   ├── audio/       # Sound effects and ambient audio
│   ├── cards/       # Upgrade card artwork
│   ├── enemies/     # Enemy sprites
│   ├── hud/         # HUD artwork and portraits
│   ├── menu/        # Main menu artwork
│   ├── player/      # Character sprites and animations
│   └── training/    # Training room artwork
└── src/
    ├── main.ts      # Main game logic and scenes
    ├── hud.ts       # Heads-up display
    ├── training.ts  # Training signs and decorative elements
    ├── enemySkins.ts# Enemy visual assets and skin definitions
    └── style.css    # Application styling
```

## Gameplay Notes

- Combat requires stamina management; avoid spending all stamina at once.
- Successful parries can create opportunities to counterattack.
- Upgrade cards provide different improvements to the player.
- The boss encounter becomes more aggressive as the boss loses health.
- Use the training room to become familiar with each character's abilities.

## Development Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server. |
| `npm run build` | Run the TypeScript check and create a production build. |
| `npm run preview` | Preview the production build locally. |

## Contributing

Contributions, suggestions, and bug reports are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Commit your changes: `git commit -m "Add your feature"`.
4. Push the branch: `git push origin feature/your-feature`.
5. Open a Pull Request.

## Credits

Created by **[Your Name / Team Name]**.

### Character Sprites

| Character | Asset pack | Artist | License |
|---|---|---|---|
| Warrior | [Heavy Knight](https://jahnu.itch.io/heavy-knight-64-64) | Art by Jahnu | Free for personal and commercial games; modification allowed. No redistribution or resale of the asset files; no NFT, AI dataset, or crypto use. |
| Samurai | [Martial Hero](https://luizmelo.itch.io/martial-hero) | [LuizMelo](https://luizmelo.itch.io) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Knight | [Fantasy Knight](https://aamatniekss.itch.io/fantasy-knight-free-pixelart-animated-character) | [aamatniekss](https://aamatniekss.itch.io) | Free for free and commercial projects; modification allowed. No redistribution or resale of the assets on their own; no NFT or AI creation use. |

Thank you to these artists for their work. The sprites remain subject to their creators' terms, separate from any license applied to this project's code.

## Audio

Audio from Pixabay https://pixabay.com/music/search/game%20background%20dark%20fantasy/?pagi=2 , used under the Pixabay Content License https://share.google/Zwe53Mm75owEVVkXc. Attribution is not required but appreciated. The audio files may not be sold or redistributed on a standalone basis.

### Other Assets

Add credits and links for any other third-party sprites, sound effects, fonts, or assets used in the project before publishing the repository.

## License

No license has been specified yet. Unless a license is added to this repository, the default copyright rules apply and others do not automatically receive permission to reuse, modify, or distribute the project.
