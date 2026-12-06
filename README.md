# Last 48 Hours

A first-person zombie survival game that runs in the browser. There are two versions, each a single HTML file you open directly:

- **`index.html`: 3D.** Built with [Three.js](https://threejs.org/) (loaded from a CDN), with real-time lighting and shadows, a full 3D house and yard, animated zombies, fireplace flames, snow, smoke, muzzle flashes and blood. You can look up and down, and headshots do double damage. The pause menu has a High/Low graphics setting, and the resolution drops automatically if the frame rate falls.
- **`classic.html`: 2D raycaster.** The original version, now with 128 px textures, animated zombie sprites, distance fog, a flashlight beam, fire glow, falling snow and blood. It also lowers its resolution automatically on slower machines.

Both versions share the same rules and the same saved-game format, but each keeps its own save.

You have 48 in-game hours before the outbreak hits Hollis County. Drive to town, spend your $10,000 on weapons, ammo,
food, water, batteries, barricade kits, firewood and propane, then hold your house against the infected until the
evacuation helicopters arrive.

## How it plays

- **Clock:** 1 game hour = 10 real minutes by default. You can pick faster speeds on the title screen, and `Z` fast-forwards while it's safe.
- **Prep (hours 0–48):** use the car to reach town. Each store visit costs 30 minutes and each drive 45 minutes. Prices rise and stock runs out as the outbreak gets closer.
- **Outbreak (hour 48+):** the power fails and the infected arrive. They come more often at night and in a large group at midnight. They break glass, boards and doors to get in.
- **Heat:** nights fall toward −15 °C. Keep the house warm with the fireplace (firewood, 3 h per bundle) and a propane heater (8 h per cylinder). Broken windows and open doors let the heat out.
- **Batteries:** the flashlight uses a battery pack every 6 hours. The phone drains slowly and charges 40% per pack. You need a charged phone to read alerts and to call the evac helicopter at hour 120.
- **Survival:** food, water, warmth and health. Run out of any of the first three and your health drops.
- **Sleep:** press `E` at the bed in the bedroom and choose 1–12 hours. The sleep plays out in 10 real seconds, and the infected at the house will wake you.
- **House:** two front windows, one each side of the front door, plus the front and back doors.
- **Weapons:** kitchen knife, baseball bat, 9mm pistol (20 rounds, fast-firing), pump shotgun, semi-automatic hunting rifle with a scope, and a fully automatic assault rifle (30 rounds, 600 rounds/min).

## Controls

| Action | Key |
| --- | --- |
| Move · sprint | `WASD` · `Shift` |
| Look | mouse (click the view to capture it) or `←` `→`; the 3D version also looks up and down |
| Attack (hold for automatic) · reload · switch weapon | click or `Space` · `R` · `1`–`6` |
| Scope (hunting rifle) | hold right-click, or `Q` to toggle |
| Use (door, fireplace, heater, car) | `E` |
| Board up a door or window | `B` |
| Flashlight · phone | `F` · `P` |
| Eat · drink · first aid · charge phone | `T` · `G` · `H` · `C` |
| Wait (fast-forward) | `Z` |
| Sleep | `E` at the bed |
| Pause | `Esc` |

Progress autosaves in the browser's local storage.
