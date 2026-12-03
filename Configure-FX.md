# Configure FX

**Configure Settings → Essence20 FX → Configure FX** (GM only) lists every effect the module plays. They're grouped the same way as [What Plays When](What-Plays-When):
- Attacks
- Area attacks
- Damage, Defeat and healing
- Conditions
- Morph, Transform and Zords
- Story Points, Spellcasting and teamwork
- Combat start, rounds and turns

## Each row

| Field | What it does |
| --- | --- |
| **On** | Untick it to turn just this effect off |
| **Animation** | A Sequencer database path such as `jb2a.impact.004.blue`, or any video file (**Browse**). Leave it empty to keep the module's own, which shows greyed |
| **Sound** | A sound file (**Browse**), or `none` for silence. Leave it empty to keep the module's own |
| **Mute** button | Sets the sound to `none`: the field shows struck through. Click it again for the default |
| **Volume** | This effect's volume, on top of the Effect volume setting |
| **Preview** | Plays the effect on the selected token. An attack also needs another token targeted |
| **Reset to default** | Clears the row back to the module's own |

**Save** keeps your changes for the whole table.

## Sharing a setup

- **Export** saves every change you've made as a JSON file.
- **Import** reads one back in. The window says how many changed effects it read, and you press **Save** to keep them. A file that isn't an Essence20 FX export is refused.

This lets tables share their setups, or a GM move a setup between worlds.

## A character's own effects

Owners of a character have an **Effects** item in its sheet's header menu. It opens the same list for just that character, played on top of the GM's. Empty fields keep the table's version, and Preview plays only for you. It also has:

- **Effect colour.** Used for Morphing and Spellcasting instead of the sheet colour: a hex colour such as `#ff2266`. Leave it empty to use the sheet's colour.
- **Faction emblem.** Which of the GM's faction emblems this character wears:
  - *Automatic* follows the character's Faction item, then its folder.
  - *None* shows no emblem.
  - Or pick a faction by name. See [Faction Emblems](Faction-Emblems).

## How the layers stack

Each layer below overrides the ones before it:
1. **The module's own preset.** This depends on the damage type, the weapon style and the actor's game line.
2. **The GM's Configure FX.**
3. **The character's own Effects.**
4. **Each player's own settings:** Reduced motion, and Sequencer's mute options.
