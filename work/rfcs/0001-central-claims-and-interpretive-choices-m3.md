---
title: "RFC 0001: Central claims and interpretive choices (M3)"
status: accepted
owner: governance-steward
---

# Context

Spec *Major design decisions* (`work/spec.md:123-126`) requires that choosing
the central claims, and choosing an interpretation of a central argument among
plausible alternatives, be documented in RFCs. During M2/M3 the mapper and
annotator built the map and annotations of the first coverage target (both
position texts, whole-corpus slice) around four such decisions, flagged in
`work/plan.md` (M2/M3 tasks) and traced to open questions F1–F3 of
`work/synopsis.md`. This RFC records them so later milestones (reconstruction,
formalization) inherit settled targets.

# Proposal

Record the following as the project's central-claim identification and
interpretive choices (all clarifying, not breaking: no change to goals,
targets, standards, scope or scale — `invariants.md` §4).

## 1. Central claims

- **[Pro-G8 These]** (Haug, `corpus/g8g9-2-haug-pro-g8.md:5`): G8 was
  introduced hastily, but must not be rolled back to G9; it should be improved
  (optimized curricula) and integrated into the Ganztagsschule concept.
- **[Contra-G8 These]** (Marcus, `corpus/g8g9-3-marcus-contra-g8.md:17`): G8
  has pronounced disadvantages and only minor advantages.
- **[Ökonomischer Nutzen von G8]** (implicit, attributed; `marcus:7`): the
  reform's promised economic benefit — younger graduates, earlier labor-market
  entry, relief of the social security systems — is the implicit target of
  Marcus's refutation lines (see choice 2 below).

These anchor the key questions Q1–Q5 identified in `work/synopsis.md`
(overburden, learning quality, economic benefit, G9 return, disadvantaged
pupils), which the spec anchors in the synopsis.

## 2. Interpretive choices with rationale

1. **Marcus's target thesis — narrow verdict thesis** (`marcus:17`) chosen
   over a broader implicit policy conclusion ("return to G9"). Rationale:
   Marcus derives no explicit G9-return demand, only the question of better
   policy measures (`marcus:19`; synopsis open question F2, reading (a)). The
   economic rationale he refutes is kept as the separate implicit attributed
   claim **[Ökonomischer Nutzen von G8]** (`marcus:7`; F2), so the refutation
   arguments can attack it without over-strengthening his stated thesis —
   faithful to intended strength per `Section-IV_D_ACCURACY.md:48-49`.
2. **Haug A.6** (`haug:19-23`) is split into three argument nodes:
   `<Flickenteppich der Abschlüsse>` (a), `<Lehrermangel verschärft>` (b),
   `<Ressourcen-Argument>` (c). Rationale: [MAP-ONE-ARGUMENT-PER-NODE]
   (`argdown-mapping.md:12-15`) — three independent objections against a G9
   return, each with its own premises; fine scale individuates main objections
   (`Section-IV_B_SCALE.md:88`); annotation spans must not bundle
   heterogeneous reasons under one label (`Section-IV_D_ACCURACY.md:38`) (F1).
3. **Attribution of the reform-rationale arguments**: the two arguments
   `<Wettbewerbsfähigkeit durch G8>` and `<Entlastung der Sozialsysteme durch
   G8>` (`marcus:7`) carry `#pro-g8` tags although Marcus states them.
   Attribution reading: they voice *the reform's rationale*, which Marcus
   then refutes — they are not Marcus's own side. Per [CORE-OBJECT-LEVEL]
   (`argdown-core.md:223-224, 235`), reported positions are recast to their
   content on the object level; dialectical role is carried by edges, not
   node stance.
4. **Map relations departing from the text's indicated dialectic**, per spec
   *Accuracy of Argument Map* (map nodes may sharpen/complete relations the
   text leaves implicit):
   - `<Bessere Alternativen zur Systementlastung>` (B.6, `marcus:19`) both
     **attacks** `<Entlastung der Sozialsysteme durch G8>` and **supports**
     `[Contra-G8 These]` (F3: treated as a genuine concluding implication,
     not mere surrounding remark).
   - `<Eingespartes Jahr verpufft>` (B.4, `marcus:13`) **attacks** both the
     argument nodes `<Entlastung der Sozialsysteme durch G8>` /
     `<Wettbewerbsfähigkeit durch G8>` and the claim
     `[Ökonomischer Nutzen von G8]` — the evaporating saved year undercuts
     the rationale and the promised benefit itself.

# Method basis

- **Follows** `method/guidelines/framework_of_reference/Section-IV_D_ACCURACY.md:48-49`: central claims must faithfully restate main propositions with intended strength; underdetermined corpus → differentiate theses explicitly and document in labels/metadata (research-assistant, session ses_d7cd790e7ffe3FvcKbCJZIHKvB).
- **Follows** `method/guidelines/argdown-mapping.md:12-15` ([MAP-ONE-ARGUMENT-PER-NODE]) and `method/guidelines/framework_of_reference/Section-IV_D_ACCURACY.md:38`: one argument per node; spans must not bundle heterogeneous text — basis for the A.6 split (same session).
- **Follows** `method/guidelines/argdown-core.md:223-224, 235` ([CORE-OBJECT-LEVEL]): reported positions are recast to their content; edges carry dialectical role — basis for the `#pro-g8` attribution of the rationale arguments (same session).
- **Silent**: research-assistant asked "which methodological standards govern choosing an author's target thesis (narrow verdict vs. broader implicit policy conclusion) when no explicit policy conclusion is drawn"; no explicit rule found — closest authorities are the accuracy indicators above plus spec `work/spec.md:123-126` requiring RFC documentation; the narrow-vs-broad choice itself is a project decision recorded here.

# Implications

- `work/spec.md`: no change (decisions are recorded, not spec edits).
- `work/plan.md`: the M3 RFC task can be closed once this RFC is decided;
  M4 reconstruction must use these targets (narrow `[Contra-G8 These]`,
  implicit `[Ökonomischer Nutzen von G8]`, three A.6 nodes).
- CUE constraints: no change; existing map/annotation constraints already
  pass with these choices (map-lint/map-validate and annotation-validate
  green at M3).
- Existing artifacts: map and annotations already implement all four choices;
  this RFC retro-documents them. Reconstruction (M4) inherits them; if a
  reconstruction cannot back an edge listed in choice 4, the M4 task
  "draw only edges a reconstruction can back up" revises the map, and this
  RFC's decision is amended accordingly.

# Decision

Pending — proposed by governance-steward. No principal approval required
(clarifying; spec front matter default `approve_breaking_changes: false` is
not triggered). Project-manager may mark accepted and close the plan task.
