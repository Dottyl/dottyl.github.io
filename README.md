# Dottyl — Indie Game Studio Hub

Official web hub, publishing verification (`app-ads.txt`), and store privacy policies for **Dottyl** (*Developers Of The Things You Like*) — a solo cross-platform mobile and web game studio built over 2+ years with **Godot 4**.

🌐 **Live Site:** https://dottyl.github.io/  
🎮 **Play Patternfall in Browser:** https://dottyl.github.io/patternfall-web/  
🧱 **Open-Source Godot 4 Architecture Modules:** https://github.com/Dottyl/godot-game-architecture-kit

## Visual Showcase

| Charm Atlas (Shop Meta) | Charm Atlas (Shelf Sort Puzzle) | Charm Atlas (Farm Meta) |
| :---: | :---: | :---: |
| ![Charm Atlas Tokyo Shop](assets/showcase/charm_atlas_tokyo_shop.png) | ![Charm Atlas Puzzle](assets/showcase/charm_atlas_puzzle.png) | ![Charm Atlas Farm](assets/showcase/charm_atlas_farm.png) |

![Animals Jump Banner](assets/showcase/animals_jump_banner.png)

## Game Catalog (6 Solo-Engineered Titles)

| Game | Genre | Key Technical Features |
|---|---|---|
| **Charm Atlas** *(Атлас чудес)* | Hybrid-casual shelf-sorting puzzle + shop & farm meta | 12 themed cities & farms, `ReverseGenerator` + A* `HintGuide` on `WorkerThreadPool` (`~8,000 states/s`) with exact Java solver, `LazyCode` threaded script loader, `BakedLayer` `2.5 ms` frame budget, 3-channel `0–10` audio engine, WCAG 2.1 RGB UI theming, iOS Safari/Brave WebAudio worklet patches. |
| **Patternfall** *(Узоропад)* | Spatial block puzzle + 3D voxel cube | 5 rule modes + 3D `5×5×5` Cube (`SubViewport`), 64-bit bitboard `HandSearch` (`< 0.4 ms`), Monte Carlo 5-tier balance simulator, zero-redraw `GhostLayer`, `0 FPS` idle battery mode, live **[WebAssembly build](https://dottyl.github.io/patternfall-web/)**. |
| **Animals Jump** | Endless vertical arcade jumper | 8 non-repeating altitude biomes (`0 → 4,000+ m`), Hunt chase AI mode, modular character customizer, `GL Compatibility` migration cutting Android 16 memory from `618 → 351 MB PSS`. |
| **Bolt Out** | Multi-layer screw & pendulum puzzle | Sub-stepped `1/240 s` pendulum occlusion physics, lock-corridor `LevelGenerator` (`100%` solvable, `< 2.2%` random-click win rate), X-Ray layer view, 12 colorblind symbols, 6 procedural workbenches. |
| **Wall Hop Critters** | Vertical wall-runner across 8 biomes | Mathematically fair `SpawnRules` across velocity spikes, pooled scrolling segments & `Object Pool` (`95%` hit rate), peak frame time cut `4.1×` (`7.89 → 1.93 ms`). |
| **Lights Out Agent** | Top-down tactical stealth (40 levels) | Real-time `PointLight2D` + `LightOccluder2D` stealth (`4×4` floor chunking within ES 3.0 15-light limit), corner-aware raycasting, automated 3-star Ghost solver & `par` generator. |

## Publishing & Engineering Stack

`Godot 4.7.2` · `GDScript` · `HTML5 / WebAssembly` · `JavaScript (AudioWorklets)` · `Android SDK / Gradle` · `Java` · `AdMob (UMP/GDPR & app-ads.txt)` · `Google Play Billing` · `GitHub Pages`

## Hosted Endpoints

- `app-ads.txt` — AdMob authorized seller verification
- `charm-atlas/privacy.html` — Charm Atlas privacy policy (EN / RU)
- `animals-jump/privacy.html` — Animals Jump privacy policy (ad-supported release)
- `animals-jump/privacy-rustore.html` — Animals Jump privacy policy (ad-free release)
