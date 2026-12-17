---
title: "RFC 0002: Review decisions M7: opposition compatibility, contributory plus-edges, factive rationales"
status: accepted
owner: governance-steward
---

# Context

Review of the M2–M4 map and reconstruction artifacts surfaced three
decisions that were made during M4 reconciliation and the M7 review; they
were so far only documented as inline history comments in
`work/reconstructions/map.argdown` (lines 6–22, 62–65, 202) and in
argument-file headers. This RFC absorbs that history so the comments can be
trimmed from the map, and records the decisions at RFC level because each
sets a project-wide convention:

1. **Absence of cross-side attack edges outside the economic cluster** —
   the map carries no `[Contra-G8 These] -> [Pro-G8 These]`-style edges;
   review finding "Missing opposition" was assessed and resolved as
   *compatible, not attacking*.
2. **Contributory `+>` edges to compound theses** — 9 Haug support edges
   (`+> [Pro-G8 These]`) and e.g. `<Bessere Alternativen> +> [Contra-G8
   These]` do not entail the whole compound thesis.
3. **Factive reading of the attributed reform-rationale arguments** —
   extends RFC 0001, choice 3.

# Proposal

Three conventions, all **clarifying** (no change to goals, attribute
targets or the rationality standard; they fix how existing relations are
read — `method/guidelines/invariants.md` §4).

## Decision 1: Compatibility — no cross-side attack edges outside the economic cluster

The map carries no attack edges between the two camps outside the
economic cluster. Grounds for the review finding "Missing opposition" as
*not an error*:

- The Contra thesis (`[Contra-G8 These]`: "ausgeprägte Nachteile, nur
  geringe Vorteile", marcus:17) is **logically compatible** with the Pro
  thesis (`[Pro-G8 These]`: "G8 nicht rückabwickeln, sondern verbessern",
  haug:5) and with the premises of Haug's Lernerfolg/Studierfähigkeit
  arguments: "kein großer Unterschied, zumindest fachlich" (IQB-
  Ländervergleich) vs. Marcus's "Notendurchschnitt leicht verschlechtert"
  are compatible.
- The genuine Q1 clash **is** encoded — via the shared implicit claim
  `[Erhebliche Belastung der G8-Schüler/-innen durch G8]` (conceded by
  Haug, haug:13; asserted by Marcus, marcus:17), which is a premise of
  both `<Stress ist bewältigbar>` and `<Nachteile überwiegen>`. The camps
  disagree over what follows from the shared burden, not over the burden
  itself.

Removed ungrounded edges (record of the M4 reconciliation):

- `<Nachteile überwiegen> -> <Stress ist bewältigbar>`
- `<Nachteile überwiegen> -> <G8 funktioniert im Osten>`
- `<Nachteile überwiegen> -> <Gleiche Studierfähigkeit>`
- `[Contra-G8 These] -> [Pro-G8 These]`
- `[Pro-G8 These] +> [Ökonomischer Nutzen von G8]`

**Consequence:** the synopsis's clash table (`work/synopsis.md`)
overstates logical contradiction where it presents the theses as
incompatible. It is updated by the annotator to record this decision.

## Decision 2: Contributory `+>` convention

The 9 Haug `+> [Pro-G8 These]` edges, `<Bessere Alternativen> +>
[Contra-G8 These]` etc. are **contributory supports**: each argument
establishes one conjunct/half of the compound thesis (or removes one
claimed benefit); the normative bridge ("this consideration counts in
favor of the thesis") is carried by each reconstruction's final steps.

The map edge therefore records **argumentative contribution, not full
entailment**; formalization checks accordingly show these targets
unchecked (the target has no formula in the argument's own file). This is
a project-level convention: the method guidelines offer only the
split/bridge solution (bridge argument or intermediate claim node) and
have no weaker edge type; the convention keeps the compound thesis node —
faithful to the texts' own compound wording — and lets the edge semantics
be weaker *only* for edges to compound theses whose conjunctive bridging
is reconstructed inside the argument files.

The convention applies uniformly — including the earlier-removed
`[Pro-G8 These] +> [Ökonomischer Nutzen von G8]` edge, which failed **not
for being contributory but for lacking even a contributory bridge**
(rejecting rollback does not remove any claimed benefit of G8).

## Decision 3: Factive reading of attributed rationales (extends RFC 0001, choice 3)

The two attributed reform-rationale arguments (`<Wettbewerbsfähigkeit
durch G8>`, `<Entlastung der Sozialsysteme durch G8>`; marcus:7,
Konjunktiv "sollte … erhöhen/entlasten") are reconstructed **factively**
as the proponents' rationale claims (G8 verbessert Wettbewerbsfähigkeit /
entlastet die Sozialsysteme), not as arguments from motive. Rationale:

- The refutations (`<Wettbewerbsfähigkeit auch ohne G8>`, `<Eingespartes
  Jahr verpufft>`) attack the **rationale's content**, not its
  motivational force — the factive reading makes the reconstructed
  dialectic match the actual attack target.
- It is the stronger, more charitable target.

# Method basis

- **Follows** `method/guidelines/argdown-mapping.md:193-195` and
  `method/guidelines/argdown-reconstruction.md:156,164,178`: an attack
  edge is grounded only if the statements cannot both be true; edges must
  track the dialectic indicated by the texts (`Section-IV_D_ACCURACY.md:
  51,58`) — basis for removing the ungrounded cross-side edges
  (research-assistant, session ses_d7cc2eb31ffeQiFeqPf527oTC1; inferred
  from the grounding rules, which do not name the compatible-theses case).
- **Silent**: research-assistant asked "is a support edge from an
  argument establishing only one conjunct to the compound thesis node
  sanctioned, and what weaker edge semantics could record it"; no
  weaker edge type exists — `argdown-mapping.md:198-205,210-224` prescribe
  split/bridge instead; the contributory `+>` convention is therefore a
  project-level spec convention recorded here (same session).
- **Silent**: research-assistant asked "how should Konjunktiv-attributed
  rationales be reconstructed — factively or as arguments from motive";
  the guidelines are silent on reported speech, mood and motive
  (`Section-III_STANDARD_OF_RATIONALITY.md:72-74` notes the charitable
  choice is relative to the project's standard). The factive reading
  follows the generic accuracy indicators `Section-IV_D_ACCURACY.md:
  64,69,77` and is recorded as a project convention (same session).

# Implications

- `work/spec.md`: no change required; the conventions govern map-edge
  semantics and reconstruction reading and are recorded here. If a later
  review treats a `+>` edge to a compound thesis as an entailment error,
  point to this RFC.
- `work/plan.md`: the M7 RFC task closes once this RFC is recorded; the
  mapper trims the absorbed history comments from
  `work/reconstructions/map.argdown` (lines 6–22, 62–65, 202 and the
  argument-file header references); the annotator updates the synopsis
  clash table per Decision 1.
- CUE constraints: no change — contributory targets being unchecked in
  formalization is the expected behavior of the existing checks.
- Existing artifacts: map and reconstructions already implement all three
  decisions; no further edits needed on the content side beyond the
  trimming and synopsis update above.
- `work/rfcs/0001-…md`: choice 3 is extended, not superseded — RFC 0001
  records the *attribution* (`#pro-g8`) of the rationale arguments; this
  RFC fixes their *reading* (factive).

# Decision

**Accepted** (recorded per spec front matter: `approve_breaking_changes`
not set; all three proposals are clarifying, so no principal approval
required). The three decisions above are binding project conventions; the
map's M2–M4 history comments are absorbed here and may be trimmed from
the map by the mapper.
