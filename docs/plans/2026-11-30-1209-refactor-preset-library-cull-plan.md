---
title: Preset library cull - Plan
type: refactor
date: 2026-11-30
artifact_contract: ce-unified-plan/v1
product_contract_source: ce-brainstorm
execution: code
---

# Preset library cull - Plan

## Goal Capsule

- **Objective:** Every preset the Moire roulette deals is a curated pick that works on any snapshot and follows the content policy.
- **Means:** Cut the shipped library from 1,069 presets to 57, and move the rest to an archive the app never loads (KTD1, KTD2).
- **Product authority:** The Product Contract below. The keep list comes from `docs/ideation/2026-11-30-preset-cull-ideation.html`.
- **Stop conditions:** Stop and report if:
    - a kept preset named in R1 is missing from `public/presets.json`
    - the archive would need to live somewhere that ships to users
    - removing the root `presets.json` breaks the build
- **Execution profile:** One PR. Data and content changes plus a rebuild. No change to app logic.
- **Finishes and ships:** `lfg` pipeline. `ce-work` implements, the pipeline reviews and opens the PR, and the user merges.
- **Open blockers:** None.

---

## Product Contract

**Product Contract preservation:** changed: R2. The brand-reference exception widened from Barbie alone to every brand or franchise named in a kept prompt, because planning found more of them and R4 requires they go. See KTD4.

### Summary

The app ships 57 presets: the 56 curated survivors plus one new brand-free comic-book preset. Kept prompts are unchanged except for removing brand references. The other 1,013 move to an archive file that the app never loads, so they can be re-curated later. One presets file remains the source of truth for what ships.

### Problem Frame

The 3-slot picker deals random presets on a tiny screen, so the camera is only as good as its weakest preset. Today the shipped file holds 1,069 presets. Most are near-duplicates, one-line prompts, or presets that need a particular subject. About 250 break the content policy in `docs/solutions/conventions/`.

Commit `89a0098` removed copyright-risk presets from the root `presets.json` only. The file that actually ships is `public/presets.json`, and it still contains VAN GOGH, ANDY WARHOL, #NOFILTER and seven others.

### Key Decisions

- **Archive the cut presets instead of deleting them or keeping them reachable in the app.** This keeps them for later re-curation without bringing back the maintenance or policy risk. (session-settled: user-directed — chosen over deleting outright and over a hidden "more presets" toggle in settings) Governs R5, R6.
- **Add one generic comic-book preset as part of the cut.** No cartoon, comic or anime style survived, because every candidate named a franchise or was a one-line prompt. (session-settled: user-directed — chosen over shipping the 56 as-is and filling the gap later) Governs R3.
- **Ship survivor prompts as they are, apart from removing brand references.** Rewriting weaker prompts, such as FILM NOIR's 200 characters, is a separate pass. (session-settled: user-approved — chosen over refining or swapping the list before shipping) Governs R1, R2.
- **Don't migrate existing users.** Favorites and the visible-presets filter are already no-ops. Saved edits to presets are matched by name, and saved last-used positions are range-checked, so presets disappearing breaks nothing. Governs R7.

### Requirements

**Library contents**

- R1. The shipped library contains exactly these 56 existing presets plus the new preset from R3, and nothing else: IS IT CAKE?, LATTE ART, CANDY, COOKIE, COLLECTIBLE TOY, 3D PIN ART TOY, INFLATABLE POOL TOY, GARDEN GNOME, RUBBER DUCKIE, HOLOGRAPHIC TRADING CARD, 3D PRINT, CLAYMATION, ORIGA-ME, POP-UP BOOK, BALLOON, CLOUD NINE, FLOWERY, ICE SCULPTURE, STATUE, SAND SCULPTURE, TOPIARY, STRING ART, TINY BUBBLES, TINY SELVES, LIQUID METAL, GLASS, STAINED GLASS, KINTSUKUROI, FERROFLUID SCULPTURE, MINIATURE SET, TINY WORLD, SNOW GLOBE, FORCED PERSPECTIVE, NEON SIGN, CONSTELLATION, LIGHT PAINTING, BIOLUMINESCENT, POLAROID, CYANOTYPE, FILM NOIR, PIXEL ART, OIL IMPASTO, SEASONS TRANSFORMATION, MUSEUM EXHIBIT, PHOTO BOOTH STRIP, WANTED POSTER, BOSS BATTLE, ALIEN ABDUCTION, SPACE, CONSCIENCE, 80s PROM DATE, FUNHOUSE MIRROR, TAROT CARD, DOOR TO ANOTHER REALM, SIDEWALK CHALK ILLUSION, ANTIQUES.
- R2. Kept presets keep their existing name, categories, prompt and options, except that prompt text naming a brand or franchise as something to depict is reworded to a generic description (KTD4).
- R3. A new COMIC BOOK preset turns the photo into a comic-book panel: bold ink outlines, halftone shading, flat color. It keeps the subject recognizable, names no franchise, character, publisher or artist, and follows the existing no-rabbit constraint.
- R4. Every shipped preset follows the content policy in `docs/solutions/conventions/`: no named artists or artworks, no trademarked characters or brands, nothing illegal.

**Archive**

- R5. The 1,013 cut presets are kept in full in an archive file in the repo, with their original names, categories, prompts and options.
- R6. The app never loads, bundles or deploys the archive. Only the R1 library reaches users.

**Existing users**

- R7. Users who upgrade see the new library without errors or a reset. Presets they created themselves stay available.

**Source of truth**

- R8. One file defines the shipped library. The stale root `presets.json` (1,059 entries, not loaded by the app) no longer exists as a second copy.

### Acceptance Examples

- AE1. Covers R1, R6. Open the built app and shuffle the picker repeatedly. Every preset shown is one of the 57, and the preset count reads 57.
- AE2. Covers R4. Searching the shipped library for VAN GOGH, ANDY WARHOL, #NOFILTER, Barbie, Hot Wheels, Zelda or Twizzlers finds nothing.
- AE3. Covers R7. A user with a custom preset and an edit to a now-archived preset upgrades. Their custom preset still appears and the app loads normally.

### Success Criteria

- Any random preset a user is dealt is one the curator would stand behind.
- Re-curating later means reading the archive, not digging through git history.

### Scope Boundaries

- Rewriting or improving the prompts of kept presets beyond R2's brand edits.
- Bringing back any picker UI for browsing or filtering the full library.
- Cleaning up old IndexedDB edit records left behind for archived presets. This was considered and not built: the records are inert, because the merge only matches names that still exist in the library. Revisit if storage size becomes a problem.
- Removing the dead root-level `preset-import.js` duplicate.
- Re-curating the archive or adding presets beyond R3.
- Renaming the POLAROID preset. See Open Questions.

### Sources

- Ranked survivors and rejection reasons: `docs/ideation/2026-11-30-preset-cull-ideation.html`
- Content policy: `docs/solutions/conventions/` (AI Preset Content Policy)
- Kept-and-cut list for sharing: https://claude.ai/artifact/8ifrYsSALce1eYeYXCSeVy

---

## Planning Contract

### Key Technical Decisions

- KTD1. **The archive lives at `archive/presets-archive.json` at the repo root.** `public/` is copied into the build, and `docs/` is both the Vite output directory and the folder GitHub Pages uploads whole (`vite.config.js`, `.github/workflows/deploy.yml`). Any path under either would deploy, so the archive goes outside both. A JSON array in the same per-preset shape keeps re-curation a copy-paste. Governs R5, R6.
- KTD2. **`public/presets.json` stays the only shipped source, and the root `presets.json` is deleted.** `src/preset-import.js` fetches `./presets.json`, which Vite serves from `public/`. Nothing imports or builds the root copy. The archive replaces it as the only non-shipped preset data. Governs R8.
- KTD3. **The split is a one-off scripted transform that is not committed.** The keep list in R1 is matched exactly by name against `public/presets.json`. Kept entries keep their original order. Every other entry goes to the archive unchanged. A committed script would be dead code after one run.
- KTD4. **Brand references in kept prompts are reworded to generic equivalents.** Planning found brands named as things to depict in five kept presets:
    - CANDY: Nerds, Jolly Ranchers, Hershey's Kisses, Tootsie Rolls, Twizzlers and Red Vines become generic candy descriptions, such as tiny sour candy pebbles, hard fruit candies, foil-wrapped chocolate drops, chocolate caramel chews and licorice twists.
    - COLLECTIBLE TOY: "Matchbox or Hot Wheels package" and "Barbie-style doll package" become die-cast car and fashion-doll packaging.
    - BOSS BATTLE: the style options naming Dark Souls, Final Fantasy, God of War, Zelda and Elden Ring become genre descriptions, such as gothic dark fantasy or JRPG cinematic.
    - ANTIQUES: the "Coca-Cola bottles" example becomes soda bottles.
    - POLAROID: "Polaroid-style border" and "Polaroid captions" in the prompt text become instant-film wording.

    These stay as they are:
    - SPACE says "No Star Wars/Trek style sci-fi elements". That is a negative constraint, so it stays.
    - TAROT CARD's "Rider-Waite-Smith style" names a 1909 public-domain deck, so it stays.

    Conflict call-out: the settled keep list (user-approved) was judged on names and scores, not on full prompt text. These edits keep every kept preset while honoring R4. Governs R2, R4.
- KTD5. **The committed build output in `docs/` is refreshed in the same PR by running the existing build.** Recent commits (for example `ce95c98`) commit rebuilt `docs/` assets alongside source changes. Vite copies `public/presets.json` to `docs/presets.json`. `emptyOutDir: false` keeps `docs/plans`, `docs/ideation` and the other doc folders.
- KTD6. **COMIC BOOK follows the structure of the best-written kept prompts.** PIXEL ART is the model: a short lead line, rules for how the subject is rebuilt, palette limits, subject preservation, an explicit "do not copy any specific copyrighted …" line, and a final small-screen readability line. Fields follow the existing shape: `name`, `category`, `message`, `options: []`, `randomizeOptions: false`, `additionalInstructions: ""`. The no-rabbit restriction is the closing sentence of `message`, copied from ANTIQUES: "No rabbits, no bunny ears, no cartoon animals." No preset keeps it in `additionalInstructions`.

### Assumptions

- The POLAROID preset name stays as approved. Only the brand wording inside its prompt changes (KTD4). Renaming it is left to the user (Open Questions).
- No automated test suite exists (`package.json` has only `dev`, `build` and `preview`), so verification is a data check plus a build and a browser smoke test.

### Open Questions

**Deferred to the user (recorded in the PR body, not blocking)**

- Should the POLAROID preset be renamed, for example to INSTANT FILM, to remove the trademark from the user-visible name?

---

## Implementation Units

### U1. Split the library into shipped and archive files

- **Goal:** `public/presets.json` holds exactly the 56 kept presets. `archive/presets-archive.json` holds the other 1,013 unchanged. The root `presets.json` is gone.
- **Requirements:** R1, R5, R6, R8. KTD1, KTD2, KTD3.
- **Dependencies:** None.
- **Files:**
    - `public/presets.json` (modify)
    - `archive/presets-archive.json` (create)
    - `presets.json` (delete)
- **Approach:**
    1. Load `public/presets.json` and match the R1 names exactly. Stop if any of the 56 is missing.
    2. Write the kept entries back in their original order and in the existing JSON formatting style.
    3. Write every other entry to the archive, unchanged and in original order.
    4. Delete the root `presets.json`.
- **Patterns to follow:** The existing per-preset JSON shape in `public/presets.json`.
- **Test scenarios:**
    - Shipped file has 56 entries, and their names equal the R1 set exactly.
    - Archive has 1,013 entries, and shipped plus archive names together equal the original 1,069 with no overlap.
    - An archived entry, for example VAN GOGH, is byte-identical in content to the original.
    - Both files parse as JSON arrays.
- **Verification:** The counts and set equality above hold, and nothing outside `public/` loads the archive.

### U2. Remove brand references from kept prompts

- **Goal:** No kept prompt asks the model to depict a brand or franchise.
- **Requirements:** R2, R4. KTD4.
- **Dependencies:** U1.
- **Files:** `public/presets.json` (modify CANDY, COLLECTIBLE TOY, BOSS BATTLE, ANTIQUES, POLAROID).
- **Approach:** Apply the KTD4 rewordings in `message` and `options` text only. Names, categories and the rest of the prompt stay the same. Then re-scan every kept entry's `message`, `options` and `additionalInstructions` for capitalized proper nouns, not just the brands named above. Apply KTD4's keep-or-reword test to any brand or franchise that shows up.
- **Test scenarios:**
    - Covers AE2. A search of `public/presets.json` for Barbie, Matchbox, Hot Wheels, Zelda, Dark Souls, Final Fantasy, God of War, Elden Ring, Coca-Cola, Nerds, Jolly Rancher, Hershey, Tootsie, Twizzlers and Red Vines finds nothing.
    - CANDY still rebuilds the whole scene from varied candy types.
    - COLLECTIBLE TOY still describes packaging that adapts to the subject's type: car, action figure, person.
    - BOSS BATTLE keeps the same number of style options, each now a genre description.
    - SPACE's "No Star Wars/Trek" restriction and TAROT CARD's Rider-Waite-Smith reference are unchanged.
- **Verification:** The brand search is clean, and every edited preset reads as the same concept.

### U3. Add the COMIC BOOK preset

- **Goal:** A 57th preset fills the missing comic-book style without franchise references.
- **Requirements:** R1, R3, R4. KTD6.
- **Dependencies:** U1.
- **Files:** `public/presets.json` (add one entry).
- **Approach:** Write a prompt per KTD6 covering:
    - bold black ink outlines, halftone dot shading and flat saturated color
    - comic-panel framing, with no speech bubbles or captions so text doesn't render garbled
    - the subject kept recognizable, whether a person, pet, object or scene
    - an explicit ban on naming or imitating any publisher, franchise, character or artist
    - a small-screen readability line

  Use categories in the existing vocabulary, such as `COMIC`, `ILLUSTRATION`, `CARTOON` and `ART`. End `message` with the no-rabbit sentence per KTD6, and leave `additionalInstructions` empty.
- **Patterns to follow:** PIXEL ART's prompt structure. The `additionalInstructions` restriction wording in existing presets.
- **Test scenarios:**
    - The entry has every field the other presets have, with the same types.
    - The name is exactly `COMIC BOOK` and unique in the file.
    - The `message` contains no franchise, publisher or artist names, and ends with the no-rabbit sentence.
- **Verification:** The shipped file has 57 entries and parses. The app's preset list shows COMIC BOOK.

### U4. Rebuild the deployed output and smoke-test the app

- **Goal:** Committed `docs/` output matches the new library, and the app runs cleanly with it.
- **Requirements:** R6, R7. KTD5. AE1, AE3.
- **Dependencies:** U1, U2, U3.
- **Files:**
    - `docs/presets.json` (regenerated)
    - `docs/assets/*` and `docs/index.html` (regenerated by the build, only if the build changes them)
- **Approach:** Run the existing production build. Confirm that `docs/presets.json` equals `public/presets.json` and that no archive file appears under `docs/`. Then load the built app in a browser.
- **Execution note:** This is data and packaging. Prove it with a runtime smoke test rather than unit coverage.
- **Test scenarios:**
    - Covers AE1. The built app loads, the preset picker deals only names from the 57, and the displayed preset count reads 57.
    - Covers AE3. With a pre-existing IndexedDB modification for an archived preset name and a user-created preset, the app loads without console errors and the user-created preset appears.
    - The browser console shows no errors from preset loading.
- **Verification:** The build succeeds, `docs/presets.json` matches, and the smoke test passes.

---

## Verification Contract

- **Data check:** a one-off script or REPL check confirms:
    - 57 shipped entries, matching R1 plus COMIC BOOK
    - 1,013 archive entries
    - shipped plus archive names covering the original 1,069 with no overlap and nothing dropped
    - the AE2 brand search is clean
- **Build:** `npm run build` succeeds, and `docs/presets.json` is identical to `public/presets.json`.
- **Runtime:** a browser smoke test of the built app covers AE1 and AE3.
- **No test suite exists.** Do not add a test framework for this change.

## Definition of Done

- U1 through U4 verification passes.
- Root `presets.json` is deleted, and `archive/presets-archive.json` is committed outside `public/` and `docs/`.
- No helper script used for the split or the checks is left in the diff.
- The PR body lists the POLAROID rename question for the user.
