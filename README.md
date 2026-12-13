# Shenanigans: Cursed Brawl (Fabric, Minecraft 1.21.1)

A fast arena-brawler combat system for Minecraft inspired by the Roblox game Jujutsu Shenanigans.
Fan project: no official art, audio or code. Everything here is original.

## Get the mod (.jar) - no admin needed
1. Put this folder in a free GitHub repo (upload the files, keep the `.github` folder).
2. Open the repo's **Actions** tab, run **Build mod**, then download the **Shenanigans-mod** artifact.
3. Unzip it; the jar is `shenanigans-1.0.0.jar`.

(Or, with Java 21 and Gradle 8.10+ installed: `gradle build`, jar is in `build/libs/`.)

## Install
- Minecraft **1.21.1** with **Fabric Loader 0.16+** and **Fabric API for 1.21.1**.
- Drop `shenanigans-1.0.0.jar` and Fabric API into your `mods` folder. A portable launcher such as Prism works without admin.
- Works in singleplayer and on servers (install on both sides).

## Play
Press **K** to cycle through fighters (or `/jjs class <id>`, `/jjs list`).

| Key | Action |
|---|---|
| Left click | M1 chain: 4 hits, the 4th knocks away and stuns |
| Z / X / C / V | Skills 1-4 (cost cursed energy, have cooldowns) |
| R | Special (costs 35% awakening meter; once awakened it becomes your domain) |
| G | Awaken when the meter is full (20 s of buffs) |
| F (hold) | Block frontal hits; too much damage breaks your guard |
| Left Alt (+ W/A/S/D) | Dash / evasive: dodge, or break out of a stun. Recharges slowly, kills refill it |

Meters fill by dealing and taking damage. Domains last 8 s; two overlapping domains clash: hit the other caster to win.

## Fighters
Honored One (pull / push / blink / Hollow Beam, Infinite Void), Vessel (rush, cleave, Black Flash, Shrine Domain),
Restless Gambler (barrage, shutter dash, roll, jackpot fever, Idle Gamble), Ten Shadows (spikes, dog rush, lightning,
adapt, Max Elephant, Shadow Garden), Blood Manipulator (piercing blood, Red Scale, Supernova, Convergence, Blood Wave).

## Notes
- `/jjs charge` (op) fills every meter for testing.
- Tune damage and cooldowns in `Fighters.java` and `Abilities.java`.
