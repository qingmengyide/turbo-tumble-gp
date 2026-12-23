# turbo-tumble-gp

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/qingmengyide/turbo-tumble-gp/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/qingmengyide/turbo-tumble-gp/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

**Turbo Tumble GP** is a kart racer I wrote as one self-contained HTML file — open it and race, no install, no server, no network. You start at the back of a 12-kart grid against 11 named AI rivals (Mika, Ziggy, Pepper, Noodle, Vega, Bruno, Kiki, Otto, Luna, Dash, Pico), each with its own skill rating: they brake for corners, change lanes, dodge banana peels, pick up and fire items, and rubber-band so the pack stays honest to the final corner.

Three seeded circuits, each generated segment-by-segment from a fixed seed so every run of a track is the same course: **Coral Bay Sunset GP** (palms, sea light, golden hour), **Neon Harbor Night GP** (lit towers, neon rumble strips, rain-slick glow) and **Alpine Frost GP** (snow-capped pines, falling snow, bigger climbs). Grandstands with animated crowds line the start straight, banners and corner signs mark the course, and the start line is a proper checkered strip with countdown lights.

The racing itself: smash rainbow **? boxes** for position-weighted items — leaders roll defensive banana peels and bubble shields, trailers roll turbo mushrooms, homing seeker shells and the invincible super star. **Coins** sit in arcs on the racing line and each one raises your top speed. Hold Shift while steering to **drift**: the meter charges blue, then orange at MAX, and releasing fires the boost. Off-road slows you down, barriers and rival karts are solid, and a mid-track checkpoint stops reverse-cheating the lap counter.

The HUD keeps everything on screen at once: position and lap with a lap-progress bar, race/lap/best timers, track name with weather and temperature, a live minimap with all 12 karts, the full live leaderboard with gaps and held items, your item slot and coin count, a speedometer, and the drift/boost meter. Finishing brings a podium ceremony — top three karts, crown, confetti — plus the complete 12-racer standings and your race stats.

## Run it

Open `game/index.html` in any desktop browser. Or build the submission dossier:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Controls

| Input | Action |
|---|---|
| ↑ / W | Accelerate |
| ↓ / S | Brake, then reverse |
| ← → / A D | Steer |
| Shift / Space (while steering) | Drift — release for boost, MAX charge for a bigger one |
| E / F / Enter / click | Use item |
| P / Esc | Pause |
| M | Mute |

Menus are fully mouse-driven: pick a track card, kart colour, racer name, difficulty (Rookie / Pro / Legend) and race length (1 / 3 / 5 laps), then hit **START RACE**. Screenshot presets for reviewers: `game/index.html?shot=menu`, `?shot=race`, `?shot=finish`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
