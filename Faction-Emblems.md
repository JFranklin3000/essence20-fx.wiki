# Faction Emblems

The module ships **no faction symbols**, because they belong to Hasbro. You can use images of your own instead.

Open it from **Configure Settings → Essence20 FX → Faction Emblems** (GM only).

## The two images

Each faction (**Add a faction**) can have two images, and an optional **Tint**.

**Emblem** shows in four places:
- A badge on the token's top-left corner, a third of the token's width.
- A flash on a Morph, a Transform, or a Megazord or Combiner forming.
- Beside the character's name on their roll cards.
- Optionally, on a Dice So Nice d20.

> *Square, 128-256 px, transparent PNG or WebP. Keep it bold and simple, because it shows small.*

**Turn marker** replaces Foundry's own marker under the token whose turn it is.
- Foundry draws the marker square, at 1.5× the token's size and under the token, so only the outer ring shows. It also spins it.

> *Square, 512 × 512 px (Foundry's own size), transparent, with the design in the outer band: a ring, or the symbol repeated around it.*

A turn marker someone picked for a token by hand is never replaced.

## Picking images

- The window shows each image as it will appear: the badge on a token, and the marker with a grey disc where the token covers its middle.
- It checks each image as you pick it, and warns if the image is:
  - not square (a badge shows smaller; a marker is squashed)
  - too small (blurry) or bigger than it needs to be
  - a JPEG, which can't be transparent and shows as a box
- **Import folder** matches a whole folder to factions by file name: `cobra.png` becomes Cobra's emblem and `cobra-marker.png` its turn marker. It reports how many images matched and how many didn't.

## Who wears which emblem

A character uses the first of these that applies:
1. The emblem picked in the character's own **Effects** window, if it isn't *Automatic*. See [Configure FX](Configure-FX#a-characters-own-effects).
2. Its **Faction** item's emblem.
3. Its **folder**'s emblem, if the folder has a faction's name.

*None* in the Effects window shows no emblem.

## Switching places on and off

Each place an emblem appears has its own GM setting:
- Faction badges on tokens
- Faction turn markers
- Faction emblem flash
- Faction emblems on roll cards
- Faction emblems on dice (off by default; needs a reload)

See [Settings](Settings#faction-emblems).

The **Essence20 FX: Faction Emblems** guided tour walks through the window.
