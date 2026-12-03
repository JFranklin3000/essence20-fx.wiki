# Automated Animations

**Automated Animations** (theripper93's v14 version) is optional. It has no Essence20 support of its own, so Essence20 FX hands it each attack: the attacker, the item, every target, and which targets were hit. Misses animate as misses.

## Who animates attacks

**Attack animations by** (GM, *Configure Settings → Essence20 FX*):

| Choice | What happens |
| --- | --- |
| **Automated Animations when it has one, else Essence20 FX** (default) | Automated Animations plays an attack if the item is set up in its item menu (the *Automated Animations* button in an item sheet's header), or if its Automatic Recognition knows the item's name or its weapon's. Otherwise Essence20 FX plays it. |
| **Automated Animations for every attack** | Every attack goes to Automated Animations. An item it has nothing for plays nothing. |
| **Essence20 FX only** | Automated Animations is never asked. |

Area attacks, and everything that isn't an attack, always stay with Essence20 FX.

Automated Animations also listens to chat cards itself. While Essence20 FX handles attacks, that listener skips Essence20 attack cards, so an attack never plays twice. It animates other cards as usual.

## The Essence20 weapon entries

Automated Animations' default Automatic Recognition list is D&D-flavoured (Crossbow, Sword, Fire Bolt…), so this module offers **56 Essence20 entries** for it. They cover words such as Blaster, Laser, Rifle, Pistol, Gun, Cannon, Grenade, Launcher, Missile, Blade, Saber, Bludgeon, Claw, Bite, Staff and Lance. Each comes with a fitting JB2A animation and one of this module's sounds. Between them they recognise about 72% of the system's compendium weapons.

- A GM is offered them once. They can be added any time from **Configure Settings → Essence20 FX → Add Essence20 weapons**.
- Only names its menus don't already have are added. **Your own entries are never replaced.**
- Edit or delete them in Automated Animations' Automatic Recognition menu.
- **Sounds on the Automated Animations entries** (GM, on by default) decides whether the entries carry this module's sounds. It applies the next time they're added.
