# Competitor Registry

> Initial draft — to be validated with Ölz in first review session.
> Countries: AT = Austria, CZ = Czech Republic, SK = Slovakia, SI = Slovenia

## Priority Tier 1 — High Watch (core competitors)

| Short Name | Full Name | Countries | Categories | Notes |
|------------|-----------|-----------|------------|-------|
| Harry-Brot | Harry-Brot GmbH | AT, DE | bread, toast, rolls | Dominant German toast/bread brand, strong AT presence |
| Lieken | Lieken Urkorn / Lieken | AT, DE | bread, toast | Premium whole grain positioning |
| Ölz | Rudolf Ölz Meisterbäcker | AT, CZ, SK, SI | croissants, pastry, sweet bakery | The client — tracked for self-awareness / benchmarking |
| Gradski | Gradski mlin | SI | bread, flour | Unverified: no such company found (Dec 2026); probably Mlinotest d.d., Ajdovščina is meant, to be confirmed by Kai |
| Penam | Penam a.s. | CZ, SK | bread, toast, pastry | Largest Czech industrial baker |
| Delta Pekárny | Delta Pekárny a.s. | CZ | bread, rolls, pastry | Major Czech competitor |

## Priority Tier 2 — Medium Watch

| Short Name | Full Name | Countries | Categories | Notes |
|------------|-----------|-----------|------------|-------|
| Mestemacher | Mestemacher GmbH | AT | bread, health | German health/wholegrain brand |
| Backaldrin | Backaldrin International | AT | ingredients + branded | Ingredient + branded bakery, AT-based |
| Manner | Josef Manner & Comp. | AT | sweet bakery, wafers | AT iconic sweet bakery brand |
| Wittmann | Wittmann Fleisch und Wurstwaren | AT | pastry | Peripheral but active in convenience bakery |

## Added 2026-09-14 (Kai Heuberger, email before the 11.09. call)

Brand is the entry, the group goes in the notes. Watch priority is no longer shown in the UI (all competitors are researched the same way each month); the column stays in the database. Confirmed by Daniel on 30.09.2026: competitors stay unranked for now.

| Short Name | Full Name | Countries | Categories | Notes |
|------------|-----------|-----------|------------|-------|
| Harrys | Harrys (Barilla France SAS) | — | toast, brioche, rolls | FR market leader in pain de mie, brioche, pains au lait. Barilla brand since 2007. **Not Harry-Brot (DE), not Harris Interactive, not Harry's razors.** No documented presence in Ölz markets |
| Pasquier | Brioche Pasquier | DE | brioche, pastry, sweet bakery | FR family group, brioche > 50 % of business; DE via foodservice |
| Zito | Žito d.o.o. (Podravka) | SI | bread, toast, flour | Ljubljana. Toast and bread in SI retail. **Not Žito d.d. Osijek (HR); "žito" is also the word for grain/rye** |
| Opavia | Opavia (Mondelēz) | CZ, SK | biscuits, wafers | Tatranky, Zlaté, BeBe, Kolonáda, Fidorka. **Not Horalky** (Sedita, SK). Little overlap with Ölz — on the list at Kai's request. **Opava is also a city** |
| Dobrota | DOBROTA, a.s. | SK | bread, pastry, croissants, cakes | Regional bakery/café chain, Prievidza (dobrota.sk). **"dobrota" is an everyday word in CZ/SK/SI/HR** |

Already on the list, also named by Kai: La Fournée Dorée (Tier 2), 7DAYS (Tier 1).

## Signals from outside the target markets (decided 2026-09-30)

Harrys and Pasquier (France), Hovis and Warburtons (United Kingdom) and La Fournée Dorée's
French activity are researched every month, and their signals **go into the import and the
editions** — Daniel, 30.09.2026. Until then the UK signals were left out (September run).

- In the competitor prompt, the market field lists the home market: "Frankreich" for Harrys
  and Pasquier, "Vereinigtes Königreich" for Hovis and Warburtons.
- In the import JSON these signals carry `country: null`: the app knows only AT, DE, CZ, SK
  and SI, and the country filters stay on Ölz markets.
- No separate "Ausland" file any more — one import per run.

Production note (2026-09-29): 7DAYS, Backaldrin, Delta Pekárny and Gradski mlin were missing
from the production `competitors` table (seed ≠ production) and were added by SQL; all 28
are active. Check production, not the seed, before a run.

## Priority Tier 3 — Low Watch / Radar

| Short Name | Full Name | Countries | Categories | Notes |
|------------|-----------|-----------|------------|-------|
| Schulstad | Schulstad (Lantmännen) | AT import | toast, rolls | Nordic-origin, present in premium AT retail |
| Fazer | Fazer Group | AT import | bread, pastry | Finnish, growing in DACH |
| Private label | Various retailer PL | AT, CZ, SK, SI | all | Spar, Rewe, Lidl own-label bakery signals |

## Countries covered

| Code | Name | Notes |
|------|------|-------|
| AT | Austria | Primary market, home market for Ölz |
| CZ | Czech Republic | Key export market |
| SK | Slovakia | Combined with CZ for now, treat separately once volume warrants |
| SI | Slovenia | Smaller but strategically relevant |

## Hypothesis to validate with client:
- [ ] Is Harry-Brot the #1 competitor in AT by Ölz perception?
- [ ] Should we track DE (Germany) or keep it out of scope for now?
- [ ] Are there private label developments Ölz cares about systematically?
- [ ] Is there a specific Slovenian or Slovak competitor we're missing?
