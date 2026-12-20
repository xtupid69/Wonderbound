# Wonderbound: The Lost Realms (HTML5)

Single-file HTML5 arcade platformer. Upload the zip as-is to CrazyGames (entry file: index.html).

## Controls
- Move: Arrows / WASD    - Jump: Space, Z or Up    - Shoot (hold): X or J
- Special: C or K        - Drop through platform: Down + Jump
- Pause: P / Esc         - Mute: M
- Touch: on-screen buttons appear automatically on touch devices.

## Gameplay
Hit an enemy 3 times (golems 6) to trap it in a magic orb. Touch the orb to roll it
into other enemies. Clear all enemies to finish the stage. 6 worlds x 5 stages
(the 5th is a boss). Stars (1-3) are saved per stage.

## CrazyGames SDK v3 integration (already included)
- SDK loaded from https://sdk.crazygames.com/crazygames-sdk-v3.js (game still runs without it)
- loadingStart/loadingStop, gameplayStart/gameplayStop (pause, menus, clear, game over)
- happytime on world complete and game completion
- Midgame ad between stages (every 2nd stage), rewarded ad on Game Over (+2 lives)
- Audio muted during ads and when the portal mute setting is on; game paused during ads
- Save data through SDK data module (localStorage fallback)

## Before submitting
- Test in the CrazyGames QA tool (https://developer.crazygames.com) with ?useLocalSdk
- Add the cover art / screenshots the portal asks for (not included in this zip)
- Game uses no external assets: all art is drawn in code, all audio is synthesised
