<h1 align="center">TITAN BREAKERS — FAULTLINE</h1>

<p align="center">
  Single-player 3D mech combat &nbsp;·&nbsp; 6 chassis &nbsp;·&nbsp; 6 arenas &nbsp;·&nbsp; 7 modes
</p>

<p align="center">
  <strong><a href="https://taslimzafar.github.io/titan-breakers-faultline/">▶ Play in your browser</a></strong>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/taslimzafar/titan-breakers-faultline/raw/refs/heads/main/index.html">Download the offline game</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#controls">Controls</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="QA.md">Release review and tests</a>
</p>

[![Red Maw in the hangar with Vesper Keep selected](home.jpg)](https://taslimzafar.github.io/titan-breakers-faultline/)

The eclipse over Vesper Keep makes a perfect gunsight. Hold the avenue with paired siege shells, or take a side street and ram a rival through cover. Lose your gun arm mid-fight? Raise your shield, close in with the saw, and watch the replacement come together.

## Your first sortie

1. Pick **Red Maw** in the hangar. Drag to inspect the mech and open **Loadout** to change its legs, hull, reactor, armor, heavy weapon, or tactical weapon. Each chassis remembers its own build in your browser.
2. Select **Vesper Keep** and **Free For All**. Pick **Recruit** for more forgiving aim and less incoming damage. Hit **Deploy** and press **F** to lock onto a visible rival.
3. Fire the Gatling in bursts. Use **X** for your heavy weapon and **Q** for missiles while the target is in the open. If you overheat, duck behind a tower until the weapon cools.
4. Look for green crosses on the radar. Repair kits restore hull and accelerate an arm rebuild already in progress. A normal arm repair takes 4.6 seconds.

![A missile salvo against the Colossus in Vesper Keep](battle.jpg)

## Master the counter

Raise your shield **within 0.38 seconds before an enemy hit**. A perfect guard blocks that hit, vents up to 40 heat and shortens shield recovery. If you see a red strike zone underfoot during a boss fight, dash sideways before the countdown ends.

Lock-on breaks after a second behind cover. Use a tower to escape an unfavorable duel or knock it down to reopen a firing lane.

## Pilot record

Open the rank badge in the hangar to see your XP, seven medals and local top ten. Finish matches to bank your points. Recruit awards 75% of the base score, Veteran awards 100%, and Ace awards 135%.

**Daily contract** sets the arena and Free For All mode. Reach the displayed kill target in one match and finish it for a once-daily 250 XP bonus. The contract rotates at midnight UTC. Progress lives in this browser on this device. Clearing site data resets it, and the offline copy has separate storage.

## Controls

| Action | Keyboard and mouse |
| --- | --- |
| Move and strafe | W A S D |
| Aim and fire | Mouse · Left click or Space |
| Select Gatling, flamethrower, or harpoon | 1 · 2 · 3 |
| Saw lunge | Right click or R |
| Dash or ram | Shift |
| Missiles · Shield · Target lock | Q · E · F |
| Heavy weapon · Tactical weapon | X · T |
| Switch cockpit and chase views | C |
| Adjust chase distance | + / − |
| Hold scoreboard · Toggle HUD | Tab · H |
| Mute · Pause | M · P or Esc |

On a touchscreen, enable **Touch controls** in Settings, turn the device sideways, and use the left stick to move. Drag on the battlefield to aim. **Swap** cycles primary weapons.

In Settings you can adjust aim sensitivity, change the music level independently of the master mute, or turn off pilot tips.

## Choose a fight

| Mode | Objective |
| --- | --- |
| Free For All | Face five independent pilots. Reach 12 kills or lead after 150 seconds. A tie sends the match to overtime. |
| Team Clash | Win a three-on-three race to 10 kills. |
| Colossus | Survive three boss phases with three lives. |
| Foundry Assault | Capture A and B, damage the core, then override C at half health. Finish within four minutes. |
| Titan Hunt | Destroy both marked power cells to expose the giant’s reactor. |
| Frontline | Fight five-on-five for 24 points. Kills earn one point and uplinks earn three. |
| Campaign | Carry hull damage through three battles. Choose a repair, damage boost, or cooling upgrade between fights. |

## Build your mech

| Chassis | Class | Starting heavy weapon |
| --- | --- | --- |
| Red Maw | Assault | Twin Siege · paired shells |
| Bone Crusher | Juggernaut | Hammer · close-range shockwave |
| Tempest | Skirmisher | Plasma · sustained beam |
| Arc Hammer | Artillery · quadruped | Arc Coil · chain lightning |
| Black Anvil | Bulwark | Cluster · explosive spread |
| Viper | Interceptor | Gravity · pulls rivals together |

Take a **railgun** for long sightlines, a **thermobaric strike** for groups, or an **orbital strike** to punish a stationary target.

The six arenas are **Crucible Works**, **Cinder Caldera**, **Frost Citadel**, **Dead District**, **Vesper Keep**, and **Kepler Dock**.

## Run offline or host your own copy

Download [index.html](https://github.com/taslimzafar/titan-breakers-faultline/raw/refs/heads/main/index.html) and open it in a WebGL-capable browser. The file includes Three.js, the game code, artwork, fonts, and Web Audio sound generation. The two JPEGs are README screenshots. Gameplay works without them.

For static hosting, put `index.html` at the site root. No package installation, build command, or game server is required. High and Low adapt rendering resolution to frame time. Ultra keeps full quality. Start with **Settings → Graphics → Low** on slower devices.

## Credits

Built with Three.js, WebGL, HTML5 Canvas, and Web Audio. The interface uses Anton, Rajdhani, Barlow Condensed, and IBM Plex Mono. Third-party license notices are embedded in `index.html`. The original instrumental soundtrack was generated with Sound. The hangar backdrop and arena art were generated with OpenAI image generation.
