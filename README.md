# GASP-Tactical-Shooter-Demo (Test Build)

<img width="1673" height="941" alt="GASP Thumbnail" src="https://github.com/user-attachments/assets/b5bc386d-6b16-4aec-9136-c0728ce470e8" />


**Engine:** Unreal Engine 5.8  | **Platform:** Windows PC
**Build version:** [v0.0.1-test] | **Download:** [https://github.com/Aryrenderz/GASP-Tactical-Shooter-Demo/releases/download/v1.0.0/Game.7z]

This is an early **test build**. It is built on top of Epic's **Game Animation Sample (GASP)** and adds a weapon system, and stealth-and-combat enemy AI. Expect bugs, placeholder assets and unfinished features. [Important Notes] before launching.

---

## Table of Contents

1. What's in this build
2. Features added to the Game Animation Sample
3. Key Mappings
4. Important Note
5. Getting Started
6. Future Features
7. System Specification
8. Reporting Bugs and Feedback
9. Credits

---

## 1. What's in this build

The test level lets you:

- Run around with GASP's motion-matched movement and active ragdoll system.
- Pick up, equip, holster, swap and drop weapons.
- Sneak past, get detected by, and fight enemies who patrol, investigate, call for backup, take cover and flank.

Everything here is a work in progress. Behavior may change between builds.

---

## 2. Features added to the Game Animation Sample

The base project is the unmodified **Game Animation Sample** (motion matching, Mover-based character, ragdoll, smart objects). Everything below was added on top of it.

### Weapon System

<img width="1917" height="1078" alt="Screenshot 2026-12-30 155758" src="https://github.com/user-attachments/assets/ccea2835-c108-4c4b-873d-8c88ae20da6e" />

- Weapon blueprint with imported skeletal mesh and prop meshes.
- Equip and holster with animations.
- Weapon pickup from the ground and drop with a key press.
- **Slot-swap flow:** picking up a weapon for a slot that already holds a holstered weapon equips the holstered one, drops it, then picks up the new weapon.
- Gunfire reports noise events so enemies can hear it.

### Enemy AI

<img width="1917" height="1078" alt="Screenshot 2026-12-30 155554" src="https://github.com/user-attachments/assets/2c49d1c9-6d3b-47b6-87b3-47df802b8595" />

- Shared enemy class built on the Mover character, with `Assault` as the first enemy type. Sniper is planned.
- Mover-compatible navigation: enemies walk the NavMesh using the same input pipeline as the player.
- **Patrol:** walk between random reachable points / patrol route and pause.
- **Perception:** sight and hearing, including gunshot detection.
- **Detection meter:** seeing the player fills a meter. A partial fill sends the enemy to **investigate**; a full meter, taking damage, or hearing a gunshot sends it into **combat**.
- **Investigate and alert phase:** the enemy walks to the source, searches nearby points, then returns to patrol with higher sensitivity (faster detection, longer hearing range).
- **Squad alert:** when one enemy detects you, nearby enemies are alerted and enter combat.
- **Combat:** enemies take cover, crouch and peek to fire, shoot directly when you are close, suppress, flank, and spread out to hunt for you when they lose sight.
- **Lost sight:** if the squad cannot see you for about 60 seconds, they drop out of combat and investigate, and the stealth HUD re-enables.
- **Death handling:** a dead enemy stops its timers, perception and behavior, clears its HUD indicator and ragdolls.

---

## 3. Key Mappings

### On foot

| Action | Key / Input |
|---|---|
| Move | **W A S D** |
| Look / aim | **Mouse** |
| Jump | **Space** |
| Sprint | **Left Shift** |
| Crouch | **C**  |
| Walk | **Ctrl** |

### Weapons

| Action | Key / Input |
|---|---|
| Fire | **Left Mouse Button** |
| Aim | **Right Mouse Button** |
| Equip / holster weapon | **Tab** |
| Pick up weapon | **E** |
| Drop active weapon | **X** |
| Reload | [R] |

### Vehicle

| Action | Key / Input |
|---|---|
| **Enter / exit vehicle** | **F** |
| Accelerate | **W** |
| Brake / reverse | **S** |
| Steer |**A / D** |
| Handbrake | **Space** |

### Debug (Or if character get stuck somewhere)

| Fly | **Z** |
|---|---|

---

## 4. Important Notes

Sliding looks odd in the build version, but works fine on editor (expect animation artifacts). There is currently no restart option on death, so the game must be closed entirely and reopened to play again. Also, the character might fall through the floor while exiting a vehicle, use the *Fly* key to get the character to a certain height to fix it.

<img width="1917" height="987" alt="Screenshot 2026-12-30 202749" src="https://github.com/user-attachments/assets/80d0e042-6973-488b-b978-9b18e3aaa108" />


## 5. Getting started

1. Extract the build and run `GASP.exe`.
2. Wait for the test level to load.
3. Play the level to test around shooting and enemy AI
4. On death, restart the application entirely.

---

## 6. Future Features

- Death restart on player death.
- Weapon Attachments.
- Sniper enemy type.
- Enemy callout, combat, investigation and alert animations and sound cues.
- Vehicle get-in animation and safe exit placement.
- Car handling tuning and engine audio.
- Additional weapons and full weapon slot variety.
- Stealth kills.

---

## 7. Development System Specifications

|OS | CPU | GPU | RAM |
|---|---|---|---|
| Windows 10 / 11 64-bit | i7 10th Gen | GTX 1650ti | 16 GB |

Any system with similar specification or higher should be able to run the game efficiently.

---

## 8. Reporting Feedback

I would love any feedback, please reach me out:

1. What happened and what you expected.
2. Any recomendation.
3. A screenshot or short clip if possible.

Send feedback to: [aryanshdutta2005@gmail.com].

---

## 9. Credits

- **Developer:** Aryansh Dutta
- **Base project:** Game Animation Sample by Epic Games
- **Engine:** Unreal Engine 5.8
- *All assets used are free to use on fab and sketchfab*
