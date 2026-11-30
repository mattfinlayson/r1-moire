---
title: AI Preset Content Policy — Copyright and Safety
date: 2026-05-02
category: conventions
module: ai-presets
problem_type: convention
component: documentation
severity: medium
applies_when:
  - "Adding presets that recreate or reference copyrighted artworks"
  - "Including options that depict illegal activities (vandalism, theft scenarios)"
  - "Reviewing preset content for brand/legal safety"
  - "Editing, adding, or restoring presets in public/presets.json or archive/presets-archive.json"
last_updated: 2026-11-30
tags:
  - presets
  - copyright
  - content-moderation
  - legal-safety
  - vandalism
  - art-reproduction
  - ai-content-policy
---

# AI Preset Content Policy — Copyright and Safety

## Context

Moire ships a curated library of AI presets that transform user photos. Some presets recreated the styles of famous copyrighted artworks (Van Gogh, Warhol, Dali, and others). Some referenced trademarked characters (Pokemon, Studio Ghibli) or depicted illegal activities (vandalism). The project decided to remove these for legal and content-safety reasons.

## Where presets live (read this before editing)

- **`public/presets.json` is the only file the app ships.** `src/preset-import.js` (`loadPresetsFromFile`) fetches `./presets.json`. Vite serves that from `public/` and copies it to `docs/presets.json` on build. GitHub Pages deploys `docs/`.
- **`archive/presets-archive.json` holds presets that were cut from the library.** It sits outside `public/` and `docs/` so it is never served or deployed. Restoring a preset means moving it into `public/presets.json`, and it must pass this policy first. Most archived entries were cut for quality, but about 250 were cut for breaking this policy.
- **There used to be a second, unshipped copy at the repo root.** The first cleanup below edited only that root copy, so the removed presets kept shipping from `public/presets.json` for months. The root copy has since been deleted. Never reintroduce a second preset file.

## What Was Removed

**22 presets deleted from the root copy** in commit `89a0098`. This did not take effect in the shipped app, because the shipped file was `public/presets.json`. They actually left the shipped library in the later cull to a curated library, and they now sit in `archive/presets-archive.json` with the rest of the cut presets:

| Preset | Reason |
|--------|--------|
| AMERICAN GOTHIC | Grant Wood painting reproduction |
| ANDY WARHOL | Pop art style reproduction |
| DALI | Salvador Dali style reproduction |
| JOHANNES VERMEER | Dutch master style reproduction |
| O'KEEFFE | Georgia O'Keeffe style reproduction |
| POLLOCK | Jackson Pollock style reproduction |
| REMBRANDT | Dutch master style reproduction |
| VAN GOGH | Post-impressionist style reproduction |
| SECOND TO LAST SUPPER | Da Vinci "Last Supper" parody |
| GHIBLI CAM | Studio Ghibli animation style (highly litigious) |
| POKEMON MODE | Nintendo character IP |
| POKEDEX | Nintendo character IP |
| CHAPULIN COLORADO | Copyrighted Mexican TV character |
| DIA DE LOS MUERTOS | Cultural icon / trademark concerns |
| MILK CARTON | Missing persons aesthetic (problematic) |
| GENETIC BLUEPRINT, GEOMETRIC MONOCHROME RICE EXPRESSION, GHOST, HAITIAN NAIVE ART, JOSE GUADALUPE POSADA, MACRAME, MILLENNIALS | Miscellaneous removals |

**Vandalism option removed** from the BUSTED preset: option "002" — "Vandalism with spray paint, caught on camera."

## Guidance

When curating AI presets, remove any that:

1. Directly recreate the style or visual language of copyrighted artistic works — especially living artists or estates that actively enforce IP
2. Contain references to trademarked characters or brands (Pokemon, Ghibli, Nintendo, Disney, etc.)
3. Depict or glorify illegal activities (vandalism, theft) — even humorous ones create content liability
4. Could be interpreted as mocking or trivializing serious subject matter

## Why This Matters

- AI image generation is under active legal scrutiny worldwide. Copyright holders are increasingly aggressive about AI recreations of their IP
- App stores reject apps that facilitate copyright infringement or depict illegal activities
- The Rabbit R1 operates in a regulated marketplace — content liability falls on the app developer
- Preemptive removal is far cheaper than responding to DMCA takedowns, legal threats, or app store rejections

### Checking a preset for brand references

Checking only the preset name, or only a list of brands you already know about, misses brands buried in the prompt body. In the cull, a hand-made brand list caught COLLECTIBLE TOY, BOSS BATTLE and ANTIQUES. A scan for capitalized words mid-sentence then found more:

- CANDY named Werther's, Nerds, Jolly Ranchers, Hershey's, Tootsie, Twizzlers, Red Vines, Jelly Belly, Bayside and Pop Rocks.
- FLOWERY named the Rose Parade.

To check a preset:

- Scan every text field: `message`, each option's `text`, and `additionalInstructions`.
- Look for capitalized words that appear mid-sentence, then judge each hit.
- Replace a brand the model is asked to *depict* with a generic description, such as "die-cast toy car blister pack" instead of Hot Wheels.
- Leave a brand named only in a *negative constraint*, such as SPACE's "No Star Wars/Trek style sci-fi elements". It steers the model away from the IP.
- Leave public-domain references, such as TAROT CARD's 1909 Rider-Waite-Smith deck.

## When to Apply

- When reviewing new presets before merging: check every text field for recognizable IP references (artist names, character names, trademarked terms), using the scan above
- When a third-party platform updates their content guidelines
- Periodically re-audit presets as AI copyright law evolves (the legal landscape is changing rapidly)
- Before any public release or marketplace submission

## Examples

**Before (rejected):**
```json
{
  "name": "VAN GOGH",
  "prompt": "Transform this image into a Van Gogh painting with bold brushstrokes and vibrant colors"
}
```

**After (acceptable):**
```json
{
  "name": "POST-IMPRESSIONIST",
  "prompt": "Transform this image in a post-impressionist style with bold brushstrokes and vibrant colors"
}
```

The technique (brushstrokes, color palette) is fine. The artist's name as a brand is not.

## Related

- Commit `89a0098` — Remove art reproduction presets (copyright concerns) and vandalism option. This applied to the unshipped root copy only.
- Preset library cull plan: `docs/plans/2026-11-30-1209-refactor-preset-library-cull-plan.md`
- Ranked kept and cut presets with reasons: `docs/ideation/2026-11-30-preset-cull-ideation.html`
