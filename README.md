# Wonderbound: The Lost Realms

An original single-screen arcade platformer for the browser. Trap enemies in magic
orbs, roll them into their friends, and fight your way through six themed worlds.

Everything lives in one `index.html` with no dependencies, build step or asset files.
All art is drawn in code and all audio is synthesised with the Web Audio API.

## Gameplay

- **Trap and roll:** hit an enemy 3 times (golems take 6) to trap it in an orb, then touch the orb to roll it into other enemies. Orbs break on the third wall bounce.
- **Chain kills:** one rolling orb that takes out 2 or more enemies earns a speed boost (3 to 5 seconds). 3 or more also gives a 4-second shield, which doesn't stack.
- **6 worlds, 30 stages:** each world has 4 stages and a boss, with its own look, enemies and mechanic:

| World | Mechanic |
|---|---|
| Whispering Woods | Spring mushroom pads |
| Sugarland | Platforms that crumble and return |
| Ember Caverns | Telegraphed lava eruptions |
| Coral Kingdom | Water currents that push you sideways |
| Sky Kingdom | Moving platforms |
| Forgotten Castle | Platforms that blink out of existence |

- **4 heroes, each with a special ability:**
  - **Nimbo** (wind, balanced): Tornado pulls enemies in.
  - **Ember** (fire, attack): Fire Burst blasts nearby foes.
  - **Moss** (nature, defence): Vine Ward shields and traps.
  - **Vex** (shadow, agility): Shadow Step teleports forward.
- **Unlockable heroes:** you start with Nimbo. Clear stage 1 to unlock Ember, stage 2 for Moss, and stage 3 for Vex.
- **Pickups:** coins, hearts, attack and speed boosts, shields and stars.
- **Stage ratings:** 1 to 3 stars per stage, saved between sessions.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | Arrows / WASD | On-screen buttons |
| Jump | Space, Z or Up | On-screen button |
| Shoot (hold) | X or J | On-screen button |
| Special | C or K | On-screen button |
| Drop through platform | Down or S | On-screen button |
| Pause / Mute | P or Esc / M | Pause button |

Touch controls appear automatically on touch devices.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## CrazyGames

The game includes CrazyGames SDK v3 integration (it still runs without the SDK):
loading and gameplay events, midgame ads between stages, a rewarded ad for extra lives
on Game Over, audio muting during ads, and progress saving through the SDK.
To submit, zip `index.html` at the root and upload it in the
[CrazyGames Developer Portal](https://developer.crazygames.com).

## Credits and originality

Characters, worlds, enemies and stage designs come from the original Wonderbound design
pack. The game takes its genre inspiration from classic fixed-screen arcade platformers,
but uses no art, audio, code or level layouts from any existing game.

## License

MIT License

Copyright (c) 2026 xtupid69

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
