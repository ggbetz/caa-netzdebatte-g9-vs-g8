---
title: Dynamic Project Plan
owner: project-manager
profile: systematic
---

# How To Use This Plan

This plan defines current and near-term work. It grows iteratively — start with a few tasks, add more as work unfolds.

**Status markers**: `[ ]` planned, `[~]` delegated / in progress, `[x]` completed

**Task format**: One task per line, short verb phrase. Optional tags in parentheses:
- `agent:` project-manager | research-assistant | annotator | mapper | reconstructor | governance-steward | review-lead
- `milestone:` M0–M8, M<n>, R<n>

**As you work**: Mark progress, adapt dynamically, delete obsolete tasks (keep `[x]` tasks in place until their milestone is reached), reopen completed ones when later work warrants it, add new tasks or milestones, make generic tasks concrete with specific targets (file names, section IDs, page ranges).

# Current Project Phase

*Label:* complete

*Legend:* nascent (initialization) → growing (building toward first viable prototype) → mature (iterating with fallback) → complete (stable)

# Order and Slicing

**Order** (fixed): synopsis → sections → map → annotations → reconstructions → formalization. The map leads: annotations mark the mapped arguments and claims and follow its relations. Change the order only by RFC.

**Slicing** (your choice, unless the charter sets it): run this order on one slice at a time, or each step on the whole corpus before the next, or one pilot slice first and then the whole corpus. Prefer slices for a long corpus of loosely connected texts, the whole corpus for a short or tightly interlocked one.

*Slicing:* whole corpus (the two position texts) in one coverage target — the corpus is short (~1,200 words of covered text) and tightly interlocked as a pro/contra debate, so artifact-at-a-time over the whole corpus is cheaper than slicing. The background text `g8g9-1-van-ackeren-hintergrund.md` is excluded from coverage (charter: scope).

# Project Milestones

Each milestone covers a part of the corpus (a slice or the whole corpus); name it in the milestone line. A milestone counts as reached only when the named validators show no errors for that part (definition of done — attach validator output when marking complete). Validators check all of `work/`; errors outside the milestone's part don't block it.

**Adapting milestones.** Revise milestones freely — reword, split, merge, add, re-sequence, redefine what counts as reaching one. They're your tool for tracking progress toward the spec. Three limits: never edit `work/spec.md` (if it needs to change, propose an RFC via the governance-steward — `invariants.md §4`); keep the artifact order above; and keep milestones honest — reaching one must mean real progress on actual spec requirements, so that finishing them all means the spec is met. Milestones measure coverage, not freeze points: reaching the reconstruction or formalization milestones may reopen the synopsis, annotations or map, and such revision tasks belong in the plan like any other.

**Restructuring milestones.** An accepted major revision opens one: `R<n> <what changes>`, with the current `just all-stats` and the numbers you expect to drop. While it is open, validate checks may be red; lint stays green. It closes when `just all-validate` is green again and the review-lead confirms the finding is resolved; a consolidation pass follows.

- [x] **M0** Project initialized — `just corpus-lint` green (corpus normalization clean); charter exists (`work/rfcs/0000-project-charter.md`); its follow-ups applied: milestone rewordings below, background-consultation task added; slicing chosen (whole corpus)
- [x] **M1** Corpus surveyed and sectioned: coarse synopsis, and a sections-only annotation file for every corpus file, titled from the synopsis — `just synopsis-lint` green (annotator report), `just annotation-lint` green (verbatim: passed, 0 errors), `just annotation-validate` green (verbatim: passed, 0 errors). Background text annotated sections-only per governance-steward's spec clarification (method requires an annotation file per corpus file; non-coverage = sections only, no map items)
- [x] **M2** Argument map of the first coverage target: key claims and central arguments, no `annotation_ids` yet — `just map-lint` green, `just map-validate` green (both verbatim in mapper report), `just map-stats`: 15 arguments, 3 claims, 14 supports, 9 attacks, components 1, isolated 0 (single connected map)
- [x] Build the argument map of the first coverage target from the synopsis and the sections in work/reconstructions/map.argdown, replacing the stub placeholder; no `annotation_ids` until the annotations have spans (agent: mapper; milestone: M2) — interpretive decisions flagged: A.6 split into 3 nodes; Marcus's target = narrow thesis + implicit `[Ökonomischer Nutzen von G8]`; RFC task at M3
- [~] Mark the mapped arguments and claims as spans in the first coverage target and wire relations as in the map (agent: annotator; milestone: M3)
- [x] **M3** Annotations of the first coverage target, aligned with the map: mapped arguments and claims marked as spans, relations wired as in the map, `annotation_ids` added to the map — map-lint/map-validate/annotation-lint/annotation-validate green (verbatim in reports), alignment-validate green (verbatim: passed, 0 errors; relations-unchecked info remains until M4); alignment-stats 15/15 arguments, 3/3 claims, 18/18 spans
- [x] **M4** Reconstructions of **all mapped arguments** of the first coverage target, no formalization yet — all 15 arguments reconstructed; `just reconstruction-lint` green, `just reconstruction-validate` green (verbatim in reports), `just map-lint`/`map-validate` green, `just alignment-validate` green (my run: passed, 0 errors), map single component (re-linked via shared claim `[Erhebliche Belastung der G8-Schüler/-innen durch G8]`, conceded by Haug, asserted by Marcus; Q2 re-link rejected as untruthful — claims compatible). Interpretive record: RFC 0001; M4 edge removals in map header
- [x] **M5** Formalization of **all reconstructed arguments** (spec `formalize: all`) — `just formalization-lint` green, `just formalization-validate` green (verbatim in batch reports), all 15 arguments fully formalized (propositional, shared symbols for shared statements; repairs: implicit bridge premises added in flickenteppich, nachteile, entlastung per Z3 findings)
- [x] **M6** Baseline CAA coverage for the **two position texts** (background stays excluded) — `just all-validate` green (my own run: "all validate: passed (0 errors, 0 warnings)", 13/13 checks passed)
- [x] **M7** Consolidated CAA with baseline quality — all-validate green (13/13, my run); review-lead confirmation: all 4 major revisions and all but 2 labeling minor revs resolved (2 residual labels scheduled), consolidation verdict PASS (no Accumulation/Near-duplicates/Comment bulk), 32 judgment questions answered with evidence; screen: 31 warnings, all dismissed as documented-convention flags except 2 kept formalization wordings (scheduled)
- [x] **M8** CAA fully meeting the RRS in spec.md — review-lead final verdict: M8 reached (all-validate 13/13 and all-evaluate green on its own runs; all 29 screen flags dismissed as resolved or RFC-0002-adjudicated; full-RRS spot check green: single connected map 16 args/1 component/0 isolated, 16/16 reconstructed, formalize: all met, scope/scale/exactness/accuracy/alignment verified); no remaining blocker- [ ] **M8** CAA fully meeting the RRS in spec.md — as M7, against the full RRS

---

# Review Findings (M7) and Decisions

Review-lead report (this session) + critic pass (work/tmp/critic-pass.md): mechanically green, 32 judgment questions answered; 9 minor revisions, 4 major revisions, 2 governance suggestions.

Major-revision decisions (project-manager):
- MR1 Missing opposition: ACCEPT as documentation + synopsis update. Q1 is linked via the shared claim [Erhebliche Belastung]; Q2 "clashes" are compatible claims (M4 analysis), so attack edges would be untruthful. Record the compatibility decision in RFC; update the synopsis clash table to reflect it. No new map edges.
- MR2 Contributory `+>` convention: ACCEPT. Document the contributory-support convention in the RFC (reconstructions carry the normative bridges); ground the weakest edge (<Bessere Alternativen> +> [Contra-G8 These]) by extending its reconstruction with an explicit bridge to the geringe-Vorteile conjunct.
- MR3 Factive reconstruction of attributed rationales: ACCEPT. Confirm the factive (vs. argument-from-motive) charity reading in the RFC.
- MR4 [Ökonomischer Nutzen] anchoring: ACCEPT. Re-anchor as explicit implicit/attributed claim in the annotation (keep span, mark status; wording may shift toward "G8 bringt den versprochenen ökonomischen Nutzen").

# Current Sprint (M8 cleanups)

- [x] Title final conclusions gleiche-studierfaehigkeit (3) and zweite-chance-schwaechere (8) (agent: reconstructor; milestone: M8)
- [x] Fix 2 formalization wordings: geringe-vorteile-von-g8 (2) antecedent vs gloss; ressourcen-argument (9) two clauses vs one formula (agent: reconstructor; milestone: M8)
- [x] RFC 0001 status draft → accepted (agent: governance-steward; milestone: M8)
- [x] Final full-RRS confirmation run: all-validate + all-evaluate, review-lead verdict (agent: review-lead, project-manager; milestone: M8) — M8 reached, project complete

# Completed M7 fixes

- [x] RFC 0002 (compatibility decision, contributory `+>` convention, factive rationales) (agent: governance-steward)
- [x] Reconstructor fixes: "einigen" restored; statement labels; stress formalizations reworked; glosses unified; attribution kept; hedge bridge documented; <Bessere Alternativen> split into <Systementlastung nicht über früheren Eintritt erforderlich> + <Geringe Vorteile von G8> with grounded bridge (agent: reconstructor)
- [x] Mapper fixes: headers refreshed, tagging policy truthful, stale notes removed, Flickenteppich gist extended, comments trimmed, map node split with annotation_ids (agent: mapper)
- [x] Annotator fixes: synopsis clash table requalified (RFC 0002 D1 note); C-oekonomischer-nutzen re-anchored as implicit/attributed; split spans re-aligned (agent: annotator)

<!-- Active work: 2-4 tasks you're working on right now -->

- [x] Run corpus normalization check (`just corpus-lint`: passed, 0 errors) (agent: project-manager; milestone: M0)
- [x] Choose a slicing strategy and record it under "Order and Slicing" (agent: project-manager; milestone: M0)
- [x] Create working stub for work/synopsis.md (agent: annotator; milestone: M0)
- [x] Survey primary corpus and record main themes (agent: research-assistant; milestone: M1) — findings in work/tmp/survey-m1.md: key questions Q1–Q5 (overburden, learning quality, economic benefits, G9 return, disadvantage); decision: background text's arguments never enter the map, only inform implicit premises (charter: scope)
- [x] Draft coarse argumentative synopsis of the two position texts in work/synopsis.md (agent: annotator; milestone: M1)
- [x] Partition the two position texts into sections only, titles and summaries from the synopsis outline (`partition-into-sections`) (agent: annotator; milestone: M1) — plus sections-only file for the background text (governance-steward spec clarification)
- [ ] Consult `g8g9-1-van-ackeren-hintergrund.md` where needed to clarify ambiguities and identify implicit premises of the position texts; never annotate/map/reconstruct it (agent: reconstructor, annotator, mapper; milestones M2–M5)
- [x] Stage-two spec check: test `scope` and `scale` against the synopsis — can they be met, and are they concrete enough to choose the coverage targets? Clarify where needed, checking each change with `check-spec-consistency`; a breaking change goes the RFC route (agent: governance-steward; milestone: M1) — passed; spec clarified: key issues anchored in synopsis, coverage target = both position texts as one target
- [x] Name the first coverage target (slice or whole corpus) in this plan (agent: project-manager; milestone: M2) — whole covered corpus (both position texts), recorded in plan and spec
- [x] Build the argument map of the first coverage target from the synopsis and the sections in work/reconstructions/map.argdown, replacing the stub placeholder; no `annotation_ids` until the annotations have spans (agent: mapper; milestone: M2) — interpretive decisions flagged: A.6 split into 3 nodes; Marcus's target = narrow thesis + implicit `[Ökonomischer Nutzen von G8]`; German node wording; RFC task at M3
- [~] Mark the mapped arguments and claims as spans in the first coverage target and wire relations as in the map (agent: annotator; milestone: M3)

# Backlog

<!-- Longer-term ideas and milestone-related work -->

- [x] Mark the mapped arguments and claims as spans in the first coverage target and wire relations as in the map (agent: annotator; milestone: M3) — 18 spans (15 arguments, 3 claims), intra-file relations as in the map; cross-file edges map-only (annotation schema cannot cross files; flagged, accepted)
- [x] Add `annotation_ids` to the map and align labels and references between annotations and map (agent: mapper; milestone: M3) — 100% cross-link coverage
- [~] Record the identification of the central claims, and any choice among plausible interpretations of a central argument, in an RFC (agent: governance-steward; milestone: M3)
- [ ] Add `annotation_ids` to the map and align labels and references between annotations and map (agent: mapper; milestone: M3)
- [x] Record the identification of the central claims, and any choice among plausible interpretations of a central argument, in an RFC (agent: governance-steward; milestone: M3) — RFC 0001 (`work/rfcs/0001-central-claims-and-interpretive-choices-m3.md`), decision: accepted by project-manager; M4 reconstructions inherit the narrow Contra-G8 target and A.6 split
- [x] Draw only edges a reconstruction can back up: check the edges into the central claims and revise the map where needed (`argdown-mapping.md [MAP-EDGES-GROUNDABLE]`) (agent: mapper; milestone: M4) — 3 ungrounded edges removed (Nachteile→Stress attack; Contra→Pro claim edge; Pro→Nutzen support); map still 1 component, 0 isolated; alignment-validate green
- [x] Pilot: reconstruct 1–3 key arguments of the first coverage target in work/reconstructions/arguments/, prioritizing inferential correctness and plausibility over textual fidelity; no formalization yet (agent: reconstructor; milestone: M4) — Nachteile überwiegen, Stress ist bewältigbar, Eingespartes Jahr verpufft done; implicit premises/charity calls documented in files
- [x] Reconstruct the remaining 12 mapped arguments (Haug: Osten, Studierfähigkeit, Flickenteppich, Lehrermangel, Ressourcen, Ganztag, Zweite Chance, Gap Year; Marcus: Wettbewerbsfähigkeit durch G8, Entlastung Sozialsysteme, Wettbewerbsfähigkeit auch ohne G8, Bessere Alternativen) in batches, carrying over what the pilot showed (agent: reconstructor; milestone: M4)
- [x] Formalize all 15 reconstructed arguments consistently, as appropriate for their systematic complexity (`formalize: all`) (agent: reconstructor; milestone: M5) — shared symbols: pro-g8-bleibt, contra-g8, oeko-nutzen, erhebliche-belastung, ein-jahr-frueher, kein-nennenswert-frueher, ausgangslage-ohne-g8, keine-ausgangslage, wettbewerbsverbesserung, entlastung-erforderlich/nicht-erforderlich; flagged for review: `<Bessere Alternativen> +> [Contra-G8 These]` is contributory only (cannot formally entail the conjunctive thesis — same convention as the 9 Haug `+>` edges)
- [~] Consolidation pass before closing M6: critic phase d via review-lead, then `consolidate-artifacts` per role on its own artifacts; clean up plan and lessons (agent: annotator, mapper, reconstructor, project-manager; milestone: M6/M7) — merged into the M7 review cycle
- [ ] Formalize select key arguments consistently, as appropriate for their systematic complexity (agent: reconstructor; milestone: M5)
- [ ] Define the next coverage targets beyond the first (agent: project-manager; milestone: M6)
- [ ] Extend map, annotations and reconstructions to the whole corpus, in the artifact order and the recorded slicing (agent: mapper, annotator, reconstructor; milestone: M6)
- [ ] Consolidation pass before closing M6: critic phase d via review-lead, then `consolidate-artifacts` per role on its own artifacts; clean up plan and lessons (agent: annotator, mapper, reconstructor, project-manager; milestone: M6)
- [ ] Refine CAA to be broadly consistent with work/spec.md (agent: reconstructor; milestone: M7)
- [ ] Consolidation pass before closing M7, and again after each R-milestone closes (as for M6) (agent: annotator, mapper, reconstructor, project-manager; milestone: M7)

---

**Example of making tasks concrete**: 
- Generic: "Name the first coverage target"
- Concrete: "First coverage target: ch. 2 §2.3–2.5 (pilot slice), recorded in this plan"
