---
title: Reconstruction Requirements Specification (RRS)
subtitle: "Project: Netzdebatte — Abitur G8 oder G9?"
owner: governance-steward
profile: systematic
formalize: all  # selected | all — see "Normative Rationality Standard"
approve_breaking_changes: false  # true: breaking changes wait for principal approval (set by the principal only)
screening: {enabled: true}  # screens run in review via just all-screen (RFC 0012)
---

<!-- Tailored by onboarding; decisions and follow-ups in work/rfcs/0000-project-charter.md. Spec changes go through the governance-steward's RFC route. -->

<!-- FRAMEWORK ZONE (onboarding-immutable): from here to the PROJECT
SPECIFICATION heading, this file defines the formal framework — artifact
kinds, file layout, validator wiring. Onboarding and spec revisions must not
weaken it; the validators always rule. -->

# DEFINITIONS


## Resources

*Primary Documents*
- Argumentative texts to be analysed
- Stored in `corpus`

*Background Documents*
- Context for primary documents
- Textbooks on argument analysis 
- Technical documentation
- Stored in `method/background`


## Artifacts

*Annotation Documents*
- Free-form argumentative synopsis of primary texts 
  - File path: `work/synopsis.md`
- Annotation files
  - Mirror the *primary document* files 1:1, with identical base filenames. 
  - Mark sections, arguments and claims of *primary documents* as spans to explicate argumentative structure of texts
  - File paths: `work/annotations/**/*.yml`; renderings (generated): `work/annotated/**/*.xml`
  - Scheme and ID convention: `method/schemas/annotation.cue` (style guide: `method/guidelines/annotation.md`)
  - Reference example: `method/examples/censorship/annotations/`

*Argdown Documents*
- Contain *informal argument maps* and *formal logical reconstructions*
- Follow Argdown syntax rules and conventions
- Single central entrypoint (frontmatter and `@include` lines only; maintained by reconstructor)
  - File path: `work/reconstructions/main.argdown`
- Argument map (claims, argument gists, dialectical structure; owned by mapper)
  - File path: `work/reconstructions/map.argdown`
- Logical reconstructions (owned by reconstructor; default organization: one file per reconstructed argument, see `[FILE-SKELETON]` in `method/guidelines/argdown-core.md` for alternatives)
  - File paths: `work/reconstructions/arguments/*.argdown`
- Reference example: `method/examples/censorship/reconstructions/`

*Informal Argument Map (Argdown Snippet)*
- Part of an *Argdown document*
- Defines claims (`[label]: proposition`) and arguments (`<label>: gist`)
- Describes support (`<+`) and attack (`<-`) relations between claims and arguments
- Represented as nested list in plain text 

*Formal Logical Argument Reconstruction (Argdown Snippet)*
- Part of an *Argdown document*
- Presents the internal inferential structure of an argument in standard form
- Identifies an argument's conclusion, premises, and intermediate conclusions
- Details how the conclusion is inferred from the premises
- May provide logical formalizations

*Comprehensive Argumentative Analysis*
- Collection of *Annotation* and *Argdown* documents
- Contains annotations, argument maps, and logical reconstructions mutually referencing each other
- Represents the state of analysis of the primary corpus

*RFCs*
- Used to plan, discuss, review, refine and document major interpretative decisions or revisions of existing analyses 
- Stored at `work/rfcs`

## Attributes

See [Framework of Reference](method/guidelines/framework_of_reference/)


<!-- PARAMETER ZONE: the sections below hold this project's methodological
choices — the shipped systematic-profile defaults, unless tailored by the
onboarding agent or revised via RFC. Subsections explicitly marked as
framework remain onboarding-immutable. -->

# PROJECT SPECIFICATION


## Goals and Rationale

This project aims to create a systematically plausible and fruitful CAA of the primary corpus and shall include
1. argumentative text annotations,
2. a single, connected argument map, and
3. logical reconstructions of the individual arguments.

The overarching goals of this project are to understand:
- What are the most important key questions discussed in the primary corpus?
- What are the most plausible and interesting argumentative contributions to these issues?

The CAA shall be a suitable basis for further systematic investigations, facilitating
- rational belief formation, 
- critical assessment of widely held opinions, or 
- future deliberation.


## Normative Rationality Standard

*Type of standard and primary focus*
This project treats core arguments as aiming at deductively valid inferences in classical logic.

*Criterion for correctness of inference*
An inference is considered correct if, after suitable reconstruction, the conclusion is a deductive consequence of the premises, and no premise is redundant.

*Formalization coverage* (front matter `formalize`, typed in `method/schemas/spec.cue`)
`all`: every reconstructed argument is fully formalized; formalization checks apply to all of them.


## Documentation

Major, and only major, design decisions and refactoring steps shall be explicitly documented in RFCs to facilitate future revisions, covering, for example:
- Initial identification and subsequent revisions of what are the central claims (and issues)
- Choice of a specific interpretation of a central argument amongst plausible alternatives 
- Hermeneutic and reconstructive decisions that introduce path dependencies and affect subsequent argumentative analyses

Minor decisions and deliberation may be documented in commit messages or left undocumented altogether.


### Machine-checkable Constraints

<!-- FRAMEWORK (onboarding-immutable): validator wiring. Onboarding may add
project-specific CUE constraints (tighten-only), never relax shipped checks. -->

Some structural and alignment requirements from this RRS are (partly)
expressed as CUE constraints: `method/schemas/argdown.cue` + `work/constraints/argdown.specs.cue` (`just map-validate`) and `method/schemas/annotation.cue` + `work/constraints/annotation.specs.cue` (if present; `just annotation-validate`). The project files also
serve as a place for temporary, project- or sprint-specific checks that
are useful to enforce automatically. When stable requirements change
and are amenable to automatic checking, contributors are encouraged to
update them accordingly.


## Scope Requirements

*Scope of Annotations*
- The position texts of the corpus shall be covered (`g8g9-2-haug-pro-g8.md`, `g8g9-3-marcus-contra-g8.md`).
- The background text (`g8g9-1-van-ackeren-hintergrund.md`) is not covered by the CAA: it carries no argument or claim annotations, and it is not mapped or reconstructed. Like every corpus file, it is partitioned into sections in its annotation file (framework check: `just annotation-lint`); agents may consult it to clarify ambiguities and to identify implicit premises of the position texts.
- Arguments and claims are annotated as spans where they are mapped; the rest of the covered texts is covered by sections.

*Scope of Argument Map*
- All arguments and claims directly or indirectly related to key issues and topics shall be mapped. The key issues and topics are identified in the argumentative synopsis (`work/synopsis.md`) and revised there as the analysis progresses.
- The coverage target is the whole covered corpus: both position texts are analysed as one target, with all their argumentative material feeding into the single, connected map; there are no partial or per-text coverage targets.
- Argumentative material related to auxiliary topics may be omitted. 

*Scope of Logical Reconstructions*
- All arguments in the argument map are logically reconstructed in standard form; no argument is exempted from reconstruction as of minor relevance.


## Scale Requirements

*Scale of Annotations*
- Annotated argumentative sections shall usually cover extended passages (e.g. several paragraphs).
- Multi-sentence passages that develop a line of reasoning may be annotated as a single argument span, rather than being split into separate claims or subarguments.
- Support and attack between spans are annotated at the granularity of the map.

*Scale of Argument Map*
- The map aims at a fine-scale representation of the key claims and central arguments.
- All mapped arguments are represented at fine scale; coarse-scale mapping and higher levels of aggregation are not used.

*Scale of Logical Reconstruction*
- Fine-scale analysis is required for all reconstructed arguments, with intermediate conclusions where appropriate, and consistent formalizations.


## Exactness Requirements (Precision)

*Exactness of Annotations*
- High-resolution annotation with precise span delimitation and carefully worded descriptions are required.

*Exactness of Argument Map*
- Highly precise argument maps are required, with carefully worded gists and propositions, and a precise layout of attack and support relations.

*Exactness of Logical Reconstructions*
- High precision analyses are required for all reconstructed arguments, with careful formalizations and precisely worded gists, premises, and conclusions.


## Accuracy Requirements

*Accuracy of Annotations*
- High accuracy and exact fit of spans and descriptions to the source text are required; annotated relations follow the map where it departs from the text (*Accuracy of Argument Map*).

*Accuracy of Argument Map*
- All arguments and claims in maps should be traceable to passages in primary texts.
- Wording of argument map nodes (propositions, gists) may deviate substantially from primary texts to achieve systematic clarity.
- Mapped support and attack relations may deviate from dialectic structure as indicated in text, and should reflect actual (rather than intended) support and attack relations between argument map nodes. Where the map departs from a textually indicated relation, the annotated relation is revised accordingly, so that annotations and map agree (*Alignment Requirements*).

*Accuracy of Reconstructions*
- Minimal accuracy for each reconstructed argument: It is required that some premises or conclusions can be traced back to primary texts.
- Generally, logical reconstructions should prioritize systematic over exegetic accuracy: inferential correctness, overall plausibility, and attributability (coherence with text) of premises and conclusions is more important than textual traceability and verbatim fidelity.
- Logical reconstructions should introduce inference steps and provide formalizations in function of and as appropriate for the argument's systematic complexity and difficulty (avoiding logical over-engineering).


## Map Colours

The argument map colours show pros and cons: whether an argument supports (pro) or attacks (contra) the central claims of the debate. No further group tags are fixed; the mapper chooses the concrete colour scheme.

## Alignment Requirements

<!-- FRAMEWORK (onboarding-immutable): alignment discipline is part of the
formal framework and is mechanically checked; onboarding does not touch it. -->

Annotations, argument maps, and logical reconstructions shall be tightly aligned so that discrepancies can be used to cross-check and improve the analysis:
- Unique labels for claims and arguments consistently shall be used throughout CAA components.
- Explicit cross-references between CAA components are required at first occurrence, per `[LINK-XML-AT-FIRST-OCCURRENCE]` in `method/guidelines/argdown-core.md`: Argdown nodes carry `annotation_ids`, annotation spans carry matching `labels`, symmetrically.
- Argument gists in maps shall fit the corresponding reconstruction’s premise–conclusion structure.
- Support and attack relations in maps shall mirror annotated argumentative cross-span links.
- Support and attack relations in maps need to be grounded in the relations declared in the argument files, reflecting how conclusions and premises are logically related.

Mechanical checks (all run by `just all-validate`): cross-linking and label consistency are checked by
`just alignment-validate`; annotation-text fit by
`just annotation-validate`; structural constraints on
Argdown exports by `method/schemas/argdown.cue` + `work/constraints/argdown.specs.cue` (`just map-validate`) and on annotation files by `method/schemas/annotation.cue` + `work/constraints/annotation.specs.cue` (if present; `just annotation-validate`). Grounding of
map edges (`argdown-reconstruction.md [RECON-GROUNDING-RELATIONS]`) is checked by
`just alignment-validate`; edges with unreconstructed arguments are not checked.
