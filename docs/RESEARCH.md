# SILENT FOOTBALL — Research and technical direction

Date: 19 December 2026  
Current public prototype: Build 0.4

## Product target

Build an original, phone-first 3D football game with a convincing broadcast presentation. The goal is to improve match feel and visual credibility in measurable stages. A browser game running on a phone is not equivalent to a console engine, a professional character pipeline, or eFootball's proprietary production assets.

The project must remain usable on Android hardware. Frame pacing, download size, device heat and touch control accuracy are first-class requirements, not last-minute polish.

## Visual benchmark: eFootball

The reference is the real in-match presentation, not promotional key art:

- A broadcast-style elevated sideline camera that keeps the action readable and follows the ball rather than locking to one player.
- Human proportions and articulated full-body poses; believable gait, acceleration, turning, kicking and contact.
- A regulation-scale, textured pitch with mowing patterns, clear field markings, realistic goals and nets.
- Deep stadium composition: stands, roof, crowd, ad boards, floodlights and atmospheric perspective.
- Readable TV scorebug, match clock, event overlays and replays.
- Consistent lighting and contact shadows without making the field or players look like plastic.

KONAMI's v6.2.0 notes (3 December 2026) describe PC/console graphics changes with Unreal Engine 5.7, including higher-definition shadows, grass improvements, water splashes and flying grass. Those are PC/console claims, not a promise of identical mobile visuals. KONAMI's Android support guidance separates player graphics, stadium graphics and frame-rate settings, and notes that the lowest stadium setting removes spectators. Therefore, SILENT FOOTBALL needs mobile-specific quality presets rather than copying desktop render settings.

References:
- https://www.konami.com/efootball/en-us/topic/news/4788
- https://www.konami.com/efootball/en-us/page/overview

## GitHub and game references inspected

### WebFIFA — https://github.com/hellosafwaan/fifa

Useful design lessons: shared player/ball simulation, client/server separation, input prediction and interpolation, role-based CPU behavior, player avatar animation modules, a stadium builder and a dedicated broadcast follow camera. Its inspected constants use a regulation 105 × 68 metre field, but the project is 5-a-side. No repository LICENSE file was found during this review; no code was copied.

### FIFA19 3D simulation — https://github.com/salarkhurram989/FIFA19

Its documentation describes 22 players, collision handling, ball spin/curve, charged shooting, goalkeeper positioning and camera modes. No clear repository licence file was found during this review; no code was copied.

### Soccer AI — https://github.com/luketas/soccer-ai

Useful ideas: role-aware AI, teammate support runs, stamina-aware sprinting, passing choices and a broadcast-style camera. Its package metadata says MIT, but the inspected repository did not include a LICENSE file; no code was copied.

### Browser Football — https://github.com/Tightened1/browser-football

Useful gameplay-design references: shielding, feints, charge-and-release shooting, tackles, stamina, restarts, rules, AI difficulty, local/online match flow and simulation regression tests. No repository LICENSE file was found during this review; no code was copied.

### Football Simulator — https://github.com/AbdSattout/football

A specialist free-kick simulator. Its README describes drag, gravity, Magnus force, spin, goal/post/net collisions and RK4 integration. The README states MIT. It is not a full match engine and its code was not copied.

### NoScript Football — https://xsim75.itch.io/noscript-football

A recently updated Godot football simulation (not a browser asset pack). Its feature description is a useful gameplay benchmark: first touches, free-ball dribbling, physical duels, varied keeper reactions, surface/weather effects, referee/offside/cards, replay and match presentation. Its listed downloadable builds are for desktop platforms; it is not directly deployable as this GitHub Pages game.

### CC0 locomotion option — https://github.com/KinemIQ/Free-Game-Animations

The inspected CC0 pack provides general humanoid locomotion and game actions. It is not a football-specific library: it does not supply a complete set of dribbling, trapping, passing, shooting, tackling and goalkeeper animations. It was not added to Build 0.4.

### Rigged player model added in Build 0.4 — Quaternius Animated Men

- Source: https://github.com/kendrekaran/striker-3d
- The inspected repository README documents `assets/player.glb` as a Quaternius Animated Men character, converted from FBX to GLB, with the applicable `assets/LICENSE-quaternius.txt` file.
- The asset licence is CC0 1.0 Universal. The third-party project's game code is separate; SILENT FOOTBALL uses only the player model asset under its stated licence, not that project's code.
- Runtime URL is pinned to the inspected source commit via jsDelivr. The model is loaded once, bounding-box fitted to 1.82 m, cloned with SkeletonUtils for independent skinned skeletons, and animated through 22 independent AnimationMixers.
- The included generic animation set supports Idle, Walk and Run. It is not a set of football actions. Build 0.4 therefore improves player silhouette and locomotion, but kick/receive/tackle/keeper-save motions remain incomplete.
- Every cloned player gets team-colour material variants. A 12-second load timeout preserves the procedural player fallback if the GLB source or CDN is unreachable.
- The asset may be redistributed under CC0. Courtesy credit is documented in `CREDITS.md`.

## Architecture decisions

1. Keep rendering, input, match state, player behavior and ball dynamics as separate modules as the codebase grows.
2. Use a fixed simulation step for player movement and ball physics; keep visual interpolation separate from the simulation.
3. Use a real loose-ball model. Possession should come from foot contact, touches, control radius and body position—not permanently gluing the ball to a player's front.
4. Define formations and player roles explicitly. The AI should choose among hold-shape, press, support, overlap, recover, shoot and pass behaviors.
5. Give the goalkeeper its own positioning and save state logic.
6. Use broadcast camera logic that follows the ball and balances ball visibility with tactical context.
7. Use instancing for repeated crowd/stand details and limit expensive real-time shadows on mobile.
8. Replace procedural placeholder players with legally reusable rigged character models and football-specific animations only when the source licence and retargeting pipeline are verified.

## Build 0.4: what exists now

- 11-v-11 exhibition setup and 4-3-3 team shape.
- 105 × 68 metre pitch, procedural grass texture and field markings.
- Procedural stadium geometry, crowd instances, lights, advertising boards and goals.
- Stylized articulated player placeholders with basic procedural locomotion.
- Early-stage CPU positioning/pressing and goalkeeper tracking.
- Passing, charge shots, simplified ball spin/bounce/drag and player separation.
- Broadcast-inspired camera, scorebug, match clock, pause and full-time screens.
- Touch controls and three graphics presets.

Build 0.4 is a gameplay and presentation foundation, not photorealistic football. The player characters are still stylized primitives, the AI is early-stage, and rules, goalkeeper saves, contact animation and football-specific animation coverage remain incomplete.

## Next acceptance gates

### Gate A — Match feel
- Ball control, loose-ball pickup and first touch feel predictable.
- Passes target the right teammate and can be intercepted.
- Shot charge, direction, height and curve have meaningful effects.
- Players accelerate, decelerate, turn and collide without obvious clipping.

### Gate B — Team intelligence
- Teammates keep formation spacing, show for the ball and make forward runs.
- Defenders cover passing lanes and coordinate pressure.
- Goalkeeper tracks the ball, sets position, dives, catches and parries.
- Switching selects the useful defender without unexpectedly stealing the goalkeeper.

### Gate C — Football presentation
- Rigged player model and football-specific animation source is verified.
- Idle, jog, sprint, turn, receive, pass, shoot, tackle and keeper-save animations blend properly.
- Camera behaves like a TV match camera at attack transitions and near goal.
- Crowd, pitch, nets, lighting, scorebug and replay presentation are refined.

### Gate D — Android quality
- Profile on real target Android devices in landscape.
- Measure actual frame rate and memory, not just desktop estimates.
- Test Performance, Balanced and Quality presets.
- Verify touch controls, viewport safe areas, browser pause/resume and thermal stability.

## Integrity and licensing policy

Do not scrape eFootball assets, extract proprietary models/animations, or use real player likenesses and club marks without permission. Do not copy third-party repository code unless the repository has a verified licence compatible with this project. Prefer original assets, verified CC0/appropriately licensed packs, and explicit attribution where required.

## Known verification status

- The Build 0.4 JavaScript module passed a local syntax check before publishing.
- Static HTML checks found the expected control element IDs.
- The compressed payload stored in the repository was fetched back and its exact encoded length and checksum matched the local source.
- A browser-level live-page test was not completed in this environment. The GitHub Pages URL must still be opened on the target phone to confirm the new deployment and actual rendering.
