# SILENT FOOTBALL

An independent, mobile-first browser football game prototype built with Three.js. The target is a convincing broadcast-style match experience on Android, developed in stages and without proprietary eFootball or EA Sports assets.

## Play

**GitHub Pages:** https://acexon1212.github.io/SILENT-FOOTBALL/

Open in an updated mobile browser, rotate to landscape, allow the rigged player model to load, then tap **ENTER THE PITCH**. The first load requires an internet connection for the match bundle, Three.js and the rigged player asset.

## Build 0.4 — rigged players

- 11 vs 11 exhibition match with 4-3-3 team shape.
- Regulation 105 × 68 metre pitch with procedural turf texture and mowing patterns.
- Stadium bowl, roof, stands, instanced crowd, pitch-side LED boards, floodlights and goals with netting.
- 22 cloned, rigged Quaternius humanoid football-game characters instead of the old capsule bodies.
- Independent skeletons and animation mixers for each player; Idle, Walk and Run clips cross-fade based on movement.
- Team kit colours are applied to the cloned player materials.
- Built-in procedural player fallback remains available if the external GLB fails to load or times out.
- Broadcast-inspired elevated sideline camera with smooth action tracking.
- Ball movement with bounce, drag, curve/spin, passing, charged shooting and simplified possession.
- Basic positional AI, opponent pressure and goalkeeper tracking.
- Scoreboard, match clock, pause/restart and full-time flow.
- Android touch controls, keyboard fallback and Performance / Balanced / Quality presets.

## Controls

| Action | Touch | Keyboard |
|---|---|---|
| Move | Left virtual joystick | WASD / arrow keys |
| Pass | PASS | E |
| Shoot | Hold SHOOT, then release | Hold Space, then release |
| Switch player | SWITCH | Q |
| Sprint | Hold SPRINT | Hold Shift |
| Tackle | TACKLE | F |

Landscape orientation is required for the intended match presentation.

## Player asset and licence

The rigged character mesh comes from Quaternius' **Animated Men** pack, distributed under **CC0 1.0 Universal**. The pinned source asset is the `player.glb` file in [kendrekaran/striker-3d](https://github.com/kendrekaran/striker-3d), whose bundled `assets/LICENSE-quaternius.txt` identifies the original Quaternius CC0 licence. The model is loaded at runtime from a pinned jsDelivr URL, cloned with Three.js SkeletonUtils and recoloured per team.

The model provides generic Idle / Walk / Run motion. It is not a football-specific animation library: it does not supply authentic trapping, dribbling, passing, shooting, tackling or goalkeeper-save clips. Those remain explicit animation and gameplay-development tasks. The startup screen and `CREDITS.md` identify the asset source.

## Research references

- [eFootball official updates](https://www.konami.com/efootball/en-us/topic/news/4788) — current broadcast presentation and graphics benchmark.
- [WebFIFA](https://github.com/hellosafwaan/fifa) — modular match simulation, stadium, player, AI and camera architecture.
- [FIFA19 3D simulation](https://github.com/salarkhurram989/FIFA19) — 22-player, ball and collision concepts.
- [Soccer AI](https://github.com/luketas/soccer-ai) — team-role and teammate behaviour.
- [Football Simulator](https://github.com/AbdSattout/football) — ball-flight and spin physics.
- [Browser Football](https://github.com/Tightened1/browser-football) — shielding, feints, charge shots and match-flow concepts.
- [NoScript Football](https://xsim75.itch.io/noscript-football) — more complete football rules and simulation feature reference.
- [Football Tackle Lab](https://github.com/rblaurent/football-tackle-lab) — character-animation and mobile-stability engineering research. Its EA Sports FC-derived motion data is not used.

These projects were inspected as references. Their code and restricted assets were not copied into SILENT FOOTBALL. See `docs/RESEARCH.md` for the technical comparison and `CREDITS.md` for asset details.

## Honest status

Build 0.4 is a stronger 11-a-side foundation with rigged animated player models, but it is **not photorealistic and not an eFootball replacement**. The current players are stylized low-poly characters with only generic locomotion clips. AI, tackling, goalkeeper saves, contact, ball-to-foot animation, rules, replays, audio and real-device optimisation still need substantial work.

## Roadmap

1. Improve first touch, ball control, pass targeting, shooting feel and player contact response.
2. Add football-specific receive / dribble / pass / shoot / tackle / goalkeeper animations from verified legal sources.
3. Improve team tactics, defensive shape, offside, fouls, restarts and referee behavior.
4. Improve goalkeeper dives, catches and parries.
5. Refine camera cuts, replays, stadium atmosphere, crowd and lighting.
6. Profile actual frame rate, memory, browser stability and device temperature on Android before raising graphics settings.

## Technology

- Three.js 0.160.0 / WebGL
- HTML, CSS and JavaScript
- GitHub Pages static hosting
- GLTFLoader and SkeletonUtils for animated skinned characters
- Gzip-compressed game bundle to reduce deployment file count

No online multiplayer, official club/player licences, gambling or payment systems are included.
