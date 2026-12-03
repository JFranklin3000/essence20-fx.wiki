# For Developers

## How an effect gets played

The Essence20 system announces what happens through `essence20.*` hooks. They're listed in the system's `docs/ARCHITECTURE.md`, under "Hooks for modules". Each hook fires once, on the client that made it happen, and Sequencer sends the effect to everyone.

| Hook | Becomes |
| --- | --- |
| `essence20.rollResolved` | Attacks: hit, miss, Critical, Fumble, area hits |
| `essence20.areaPlaced` | Area bursts |
| `essence20.event` | Damage, Defeat, Conditions, Morph, Transform, Energon, Story Points, help, rerolls |
| `essence20.zordSummoned` / `zordArrived` / `zordPlaced` / `zordBoarded` / `zordDisembarked` / `zordRecalled` | The Zord moments |
| `essence20.megaformFormed` / `megaformSplit` | A Megazord or Combiner forming, separating, breaking apart |
| `essence20.requisitionGranted` | A Requisition arriving |
| Foundry's `moveToken` | Teleports: any movement that isn't walked |

On Essence20 6.0.4, which has none of these hooks, `scripts/compat.mjs` rebuilds what it can from roll cards and document changes. It switches itself off on 6.0.5 and later.

## The scripts

| File | Job |
| --- | --- |
| `scripts/init.mjs` | Registers the settings, menus and hooks |
| `scripts/moments.mjs` | Turns a hook's payload into moments |
| `scripts/presets.mjs` | What each moment plays, by damage type, weapon style and game line |
| `scripts/overrides.mjs` | Applies the GM's and the actor's Configure FX changes |
| `scripts/play.mjs` | Plays a moment with Sequencer |
| `scripts/ambient.mjs`, `ambient-state.mjs` | Lasting effects. Each client keeps its own |
| `scripts/scene-ambience.mjs` | Scene loops |
| `scripts/emblems.mjs`, `emblem-match.mjs`, `emblems-app.mjs`, `chat-emblem.mjs`, `turn-markers.mjs` | Faction emblems |
| `scripts/dice.mjs`, `dice-sets.mjs` | Dice So Nice |
| `scripts/aa-bridge.mjs`, `aa-match.mjs`, `aa-autorec*.mjs` | Automated Animations |
| `scripts/combat-stings.mjs` | Combat start, round, turn and end |
| `scripts/tours.mjs`, `tours/` | Guided tours, built on the system's `Essence20Tour` |
| `scripts/config-app.mjs`, `templates/config.hbs` | The Configure FX window |

## Tests

```
npm test
```

This uses Node's own test runner, so there's nothing to install. The tests always check:
- every sound file and every label
- that the release zip holds everything

With JB2A installed beside this module, they also check that every animation path exists.

## Releases

1. Publish a GitHub release, tagged `1.2.3` or `v1.2.3`.
2. `.github/workflows/release.yml` runs the tests, stamps the version and download link into `module.json`, zips the module, and attaches both files to the release.
3. A pre-release goes to the beta channel (`releases/download/beta/module.json`).

**A new top-level folder must be added to the workflow's `zip` line**, or it won't be in the release. The tests fail until it is.

## Licence and credits

- The code is MIT-licensed.
- The bundled sounds are CC0, from Kenney (see `sounds/CREDITS.md`).
- The animations come from JB2A, which isn't included.
- The module is built on Sequencer, by Wasp (Fantasy Computerworks).
