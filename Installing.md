# Installing

## Install

In Foundry, go to **Add-on Modules → Install Module** and paste this into **Manifest URL**:

```
https://github.com/JFranklin3000/essence20-fx/releases/latest/download/module.json
```

Then turn it on in your world's **Manage Modules**.

**Beta channel.** To be updated to each new beta, install from this URL instead:

```
https://github.com/JFranklin3000/essence20-fx/releases/download/beta/module.json
```

## What it needs

| | |
| --- | --- |
| **Foundry VTT** | v14 |
| **Essence20 system** | 6.0.4 or later; 6.0.5 or later for everything (see below) |
| **Sequencer** (required) | Plays the effects and sends them to everyone at the table. Without it, the module warns the GM and does nothing. |

## Recommended

| Module | Why |
| --- | --- |
| **JB2A - Free Content** | The animations. Without a JB2A pack only the sounds play, and the GM gets a notice. The **JB2A Patreon** pack works too. |
| **Dice So Nice** | Essence20 dice colours, emblem d20s and per-character dice. Optional: nothing else needs it. See [Dice So Nice](Dice-So-Nice). |
| **Automated Animations** (theripper93's v14 version) | Optional. Per-item attack animations, and name matching for attacks. See [Automated Animations](Automated-Animations). |

## Essence20 6.0.4 vs 6.0.5

The system announces what happens (an attack resolved, a Morph, a Zord arriving) through `essence20.*` hooks, and this module listens to them. **6.0.5 is the first version with those hooks.**

On **6.0.4** the module rebuilds most effects from roll cards and character changes instead. The GM sees a one-time notice saying so. On 6.0.4, these effects play:
- attacks, damage, Defeat and Conditions
- Morph, Transform, Energon, Megazords forming and Story Points
- everything lasting: auras, markers, badges, turn markers, scene ambience and dice

These effects need **6.0.5**:
- area bursts
- Zords arriving and leaving, and Megazords breaking apart
- Requisitions
- rerolls, and help from a teammate

The [guided tours](Guided-Tours) use the system's tour engine. Without it, no tours are offered.

## Who sees what

- An effect plays on the client of whoever made it happen, and Sequencer shows it to everyone.
- **Hidden tokens'** effects play for GMs only.
- Each attack gives its own effect to at most **8 targets**, and area bursts are capped too, so a big fight stays readable.
- Each player can turn effects or sounds off for themselves. See [For Players](For-Players).
