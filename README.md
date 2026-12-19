# SILENT FOOTBALL

SILENT FOOTBALL is an independent, mobile-first browser football prototype built with Three.js. It is an original project and does not use proprietary eFootball or EA Sports assets or source code.

## Play

**GitHub Pages:** https://acexon1212.github.io/SILENT-FOOTBALL/

Open in a current mobile browser, rotate to landscape, and tap **ENTER THE PITCH**. A first load requires an internet connection to retrieve the game bundle and Three.js.

## Build 0.3 — match-engine rebuild

- 11 vs 11 exhibition match with 4-3-3 formations and 22 active players.
- 105 × 68 metre pitch, detailed markings and procedural mowing-stripe turf.
- Stadium structure, roof, pitch-side boards, crowd instances, floodlights and regulation-sized goals with netting.
- Broadcast-style elevated sideline camera with smooth action tracking.
- Articulated low-poly player avatars with simple procedural locomotion animation.
- Ball movement with bounce, drag, spin/curve, passing, charged shooting and player collisions.
- Basic positional AI, opponent pressure and goalkeeper positioning.
- Scoreboard, clock, match pause, restart and full-time flow.
- Android touch joystick and action buttons; keyboard controls for desktop.
- Performance, balanced and quality graphics presets.

## Mobile controls

- Left joystick: move the selected player.
- PASS: pass to a teammate.
- Hold SHOOT: charge the shot; release to kick.
- SWITCH: change the controlled outfield player.
- Hold SPRINT: run faster.
- TACKLE: attempt to win the ball.

Landscape orientation is required for the intended match presentation. If the screen is portrait, the game prompts you to rotate.

## Technical notes

- Rendering: Three.js 0.160.0 / WebGL.
- Static hosting: GitHub Pages.
- The entry page loads a gzip-compressed HTML game bundle in six same-origin chunks to keep repository publishing manageable.
- External Three.js module delivery requires an internet connection.
- The graphics are deliberately scalable for mobile GPUs; this is an early gameplay prototype, not a photorealistic eFootball replacement.

## Research and inspiration

The architecture was informed by public football-game engineering examples, including:
- https://github.com/hellosafwaan/fifa — modular simulation, stadium, avatar animation, AI and broadcast camera patterns.
- https://github.com/salarkhurram989/FIFA19 — 22-player simulation, collision, possession and camera feature ideas.
- https://github.com/luketas/soccer-ai — role-based player behavior and broadcast-camera concepts.
- https://github.com/AbdSattout/football — ball-flight physics concepts.

Additional gameplay study: https://github.com/Tightened1/browser-football (shielding, feints, charged shots, match flow and rule handling) and https://xsim75.itch.io/noscript-football (a much larger Godot football simulation with advanced ball control, goalkeepers, weather, turf and referee systems). These are design references only. These projects were inspected as references; their code and assets were not copied into SILENT FOOTBALL. Where a clear reuse licence was not available, the implementation was developed independently.

## Roadmap

1. Improve ball-to-foot contact, pass targeting, shooting feel and player collision response.
2. Replace simple avatars with legally reusable rigged football characters and football-specific animation clips.
3. Expand goalkeeper saves, tackling, fouls, throw-ins, corners, offside and referee behavior.
4. Add team tactics, player attributes, formations and match presentation.
5. Profile and tune graphics on real Android devices before increasing visual complexity.

This project is a prototype. It does not include online multiplayer, licensed real-world club/player likenesses, or real-money features.
