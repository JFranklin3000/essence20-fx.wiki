# Troubleshooting

**"Essence20 FX needs the Sequencer module"**
Sequencer is required. Turn it on in **Manage Modules**. Without it the module does nothing.

**Sounds play, but there are no animations**
No JB2A pack is active, and the GM sees a notice saying so. Install and turn on **JB2A - Free Content**, or the JB2A Patreon pack. Scene ambience needs JB2A too.

**One player sees no animations**
Check that player's own settings:
- **Reduced motion** under *Configure Settings → Essence20 FX*.
- Sequencer's own effects and sounds settings.

**A notice says this world runs an older Essence20**
On Essence20 **6.0.4** the module rebuilds what it can from roll cards. These need **6.0.5** or later:
- area bursts
- Zords arriving and leaving, and Megazords breaking apart
- Requisitions
- rerolls, and help from a teammate

See [Installing](Installing#essence20-604-vs-605).

**An attack plays nothing**
Check these in order:
1. **Play effects** and **Attack effects** are on.
2. The effect's row in [Configure FX](Configure-FX) is ticked **On**.
3. If Automated Animations is active and **Attack animations by** is *Automated Animations for every attack*, an item it has nothing for plays nothing. Switch to the default. See [Automated Animations](Automated-Animations).
4. A Skill Test against a target that isn't an attack plays nothing. That's on purpose.

**An attack plays twice**
With Automated Animations active, 1.0.0-beta.1 and earlier played some attacks twice. That's fixed in the next release, so update the module once it's out.

**Only some targets got an effect**
Each attack animates at most 8 targets, to keep big fights readable.

**A hidden token's effect only showed for me**
Effects for hidden tokens play for GMs only.

**Preview does nothing**
Select a token first. To preview an attack, also target another token.

**My emblem shows as a box / looks squashed / looks blurry**
- A **box** means a JPEG, which can't be transparent. Use PNG or WebP.
- **Squashed** means the image isn't square.
- **Blurry** means the image is too small.

The Faction Emblems window warns about each of these as you pick. See [Faction Emblems](Faction-Emblems).

**No guided tours under Manage Tours**
The tours need the Essence20 system's tour engine. See [Guided Tours](Guided-Tours).
