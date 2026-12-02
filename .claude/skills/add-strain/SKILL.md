---
name: add-strain
description: Research a cannabis strain's lineage from its name and breeder, add it (and any new ancestors) to data/*.json following the project's conventions, validate, then commit and push to main so the site redeploys. Use when the user asks to add a strain to the collection, e.g. "/add-strain Wraith, Archive Seed Bank".
argument-hint: <Strain name>, <Breeder> [; <Strain name>, <Breeder> ...]
---

# Add a strain to the collection

Input: `$ARGUMENTS` — one or more `Name, Breeder` pairs, separated by `;` or new lines. The breeder may be missing or "unknown".

Read `context.md` first. Its **Data model**, **Data decisions**, **Sources** and **How to add a strain** sections are the rules; this skill is the workflow around them. The user's call is the go-ahead to edit the data, commit and push to `main` without asking again.

## 1. Check what's already there
For each pair, search `data/strains.json` by label, id and likely aliases (spelling variants, "#", "v2", "F2", "S1", breeder prefixes).
- Already present as an ancestor (`mine: false`): turn it into a collection strain (`mine: true`, set `breeder`, `url`, fill gaps). Don't duplicate it.
- Already in the collection: tell the user and only fill gaps or fix lineage if sources say so.

## 2. Research (cite every source)
In this order:
1. The breeder's own product or strain page: lineage, flower time, aroma, seed type (fem/reg/auto), height, yield, potency, notes. Its URL goes in `url`.
2. SeedFinder genealogy (`https://seedfinder.eu/en/strain-info/<strain>/<breeder>/genealogy`, slug tips in `context.md`) for the strain and then each parent, recursively, as far back as public sources go. Stop at ancestors that are already in the data with their parents traced.
3. Reputable seed bank / breeder listings only to fill gaps.

When sources disagree, follow the breeder for the strain itself and SeedFinder for deeper ancestry (as the project has done so far), draw disputed links with `kind: "dash"`, and explain it in the strain's `details.conflict` and `cross` text.

Stop and ask the user only if:
- the name matches clearly different strains from that breeder (list them), or
- no lineage source can be found at all (offer to add it as a dead end with `source: "unknown"` and no parents).

## 3. Edit the data
Keep the existing 1-space JSON formatting; append new entries at the end of each file.

**`data/strains.json`** — `{id,label,source,mine,flower,aroma,cross,url,breeder}`
- `id`: short lowercase, letters/digits only, unique. **Reuse** existing ids for the same strain (e.g. `zkittlez`, `ogkb`, `dosidos`, `gsc`, `blueberry`, `afghani`, `thai`, `pakistani`, `chemdog`) — grep before creating any ancestor.
- `source`: `archive` (Archive Seed Bank strain/ancestor), `offsite` (other breeder, parents known), `unknown` (founder or dead end, no known parents), `own` (the user's own cross).
- `mine: true` and a `breeder` for the collection strain; ancestors `mine: false` (breeder optional).
- `flower`, `aroma`: `""` unless a source states them. **Never invent values.**
- `cross`: the lineage text for the detail panel, with caveats ("per SeedFinder", "disputed", "not traced further").
- `url`: the main source page, or `""`.

**`data/edges.json`** — `{child,parent,kind?}`
- No `kind` for a normal cross; `"sel"` for a cut, pheno, F2, S1, BX or other selection of one parent; `"dash"` for unconfirmed links.
- Unnamed intermediate crosses (e.g. `(A x B) x C`) get their own node, labelled like "A x B", `source` matching its parents' breeder (usually `offsite`).
- No cycles.

**`data/details.json`** — `"<id>": {type,seed,flower,height,yield,potency,aroma,blurb,grow,notes,src,conflict}` for the collection strain. Include only fields a source supports; `src` lists source URLs. Keep `blurb` to one or two sentences in your own words.

## 4. Hand-written parts
- 3-way crosses in the Archive/Moonbow line, `(a x b) x c`: add the id to the `[.25,.25,.5]` list in `founders()` in `data-loader.js`, with parents ordered a, b, c in `edges.json`.
- `breeding.html`: add a bullet when the new strain creates a notable shared ancestor with existing collection strains; update any typed counts ("N strains · M breeders") it affects.
- `table.html`: add to the notes paragraph only for naming quirks or disputed lineage.
- `context.md`: add the strain to **Collection** under its breeder, and any lineage judgement calls to **Data decisions** (dated).

## 5. Validate
- `node scripts/validate.mjs` must print `ok: ...`; fix and rerun until it does.
- If the local preview is available (`.claude/launch.json`, server "site"), open `index.html#<id>` and confirm the tree renders, the strain chip appears under its breeder, and the console has no errors. Skip this on the web/phone if there's no browser pane; the validator also runs in CI.

## 6. Commit and push
- Stage only the files you changed (`git add data/ ...`), never `.DS_Store` or unrelated files.
- Commit to `main`: subject `Add <Name> (<Breeder>)` (or `Add <n> strains: A, B, C`); body lists the lineage, sources, and any dashed/unconfirmed links.
- `git push origin main`. If the push is rejected because `main` moved, `git pull --rebase` and push again; if that conflicts in the JSON, resolve by keeping both sides' entries and re-validate.
- Check the deploy with `gh run list --limit 1` when `gh` is available.

## 7. Report back (short)
For each strain: lineage found, ancestors added vs reused, anything unconfirmed or conflicting, and the main sources. Say the site updates about a minute after the deploy finishes.
