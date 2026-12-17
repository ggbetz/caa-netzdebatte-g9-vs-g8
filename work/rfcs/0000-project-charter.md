---
title: "RFC 0000: Project Charter"
status: living
owner: governance-steward
---

# RFC 0000: Project Charter

This charter records the onboarding decisions behind `work/spec.md`. The
spec itself is authoritative for what the rules *are*; this charter records
*where they came from* and *what was considered*.

The principal's interview answers are recorded here **verbatim** — the
charter is the audit trail of onboarding; there is no other record of the
interview. The onboarding agent's close-out check requires a Section
Decision row per parameter section and a Compiled Sources entry per
source; a decision without a recorded answer fails it.

## Profile

- Chosen profile: systematic (2026-12-17)
- Corpus at onboarding time: 3 files from bpb.de "Die Netzdebatte: Abitur: G8 oder G9?" (CC BY-SA 3.0 DE), all German, ~2,540 words: `g8g9-1-van-ackeren-hintergrund.md` (background overview, 1,351 words), `g8g9-2-haug-pro-g8.md` (pro-G8 position piece, 755 words), `g8g9-3-marcus-contra-g8.md` (contra-G8 position piece, 433 words).
- Map colours: pros/cons — "colours show whether an argument supports (pro) or attacks (contra) the central claims of the debate; no further group tags fixed" → `spec.md ## Map Colours`

## Section Decisions

One row per parameter section of the spec.

| Section | Decision | Principal's answer (verbatim) | Rationale |
|---|---|---|---|
| goals | profile default | keep | Matches the principal's aim of an extensive, detailed systematic analysis. |
| rationality-standard | profile default (with `formalize: all`) | keep | Classical-logic standard supports the wish that all arguments be formalized; front matter set to `all` accordingly. |
| documentation | profile default | keep | Major decisions in RFCs suffice for this project. |
| scope | deviation | deviate (Hintergrund excluded, all arguments reconstructed) | The background text (van Ackeren) is not covered by the CAA but may be consulted to clarify ambiguities and identify implicit premises; all mapped arguments are reconstructed. |
| scale | deviation | deviate (fine-scale everywhere) | Fine-scale, formalized analysis for all reconstructed arguments, per the "extensive and detailed" wish. |
| exactness | deviation | deviate (high precision everywhere) | High precision for all annotations, map and reconstructions. |
| accuracy | profile default | keep | Systematic priority over textual fidelity suits the systematic profile. |

## Compiled Sources

None. The principal named no additional methodological sources.

## Follow-ups for the Plan

<!-- What this interview changes in the plan template of the chosen profile
(`method/templates/plan-systematic.md`). The project-manager applies these
entries at M0 and checks them off in `work/plan.md`, not here. -->

- Milestone changes (basis: Section Decisions scope, scale, exactness):
  - M1: the synopsis and sections-only annotation files cover only the two position texts (`g8g9-2-haug-pro-g8.md`, `g8g9-3-marcus-contra-g8.md`); the background text `g8g9-1-van-ackeren-hintergrund.md` is excluded from coverage (Section Decision: scope).
  - M4: redefine from "Reconstructions of the main arguments" to "Reconstructions of all mapped arguments of the first coverage target" (Section Decision: scope).
  - M5: redefine from "Formalization of key arguments" to "Formalization of all reconstructed arguments of the first coverage target" (Section Decisions: rationality-standard with `formalize: all`, scale, exactness).
  - M6: "entire corpus" means the two position texts; the background text stays excluded (Section Decision: scope).
- Slicing: left to the project-manager (template default) — principal's Round 3 answer.
- Task: consult `g8g9-1-van-ackeren-hintergrund.md` where needed to clarify ambiguities and identify implicit premises of the position texts; it is never annotated, mapped or reconstructed (agent: reconstructor, annotator, mapper; milestones M2–M5) — Section Decision: scope.
