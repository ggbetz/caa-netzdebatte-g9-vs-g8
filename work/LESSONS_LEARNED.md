---
title: Lessons Learned Documentation
owner: project-manager
---

## Lessons

- 2026-12-17 · Subagent sessions sometimes end "completed without a text response" or break off mid-step; work is often done but unreported. Therefore: verify outcomes via files/validators, retry in fresh sessions with "write the file first, then report" and smaller scopes.
- 2026-12-17 · Delegating the complete annotation of a batch (e.g. 9 files) in one session risks aborted runs. Therefore: split large batches into 3-5-file delegations with a fixed shared-symbol table, and parallelize only across disjoint file sets.
- 2026-12-17 · Grounding checks bind map edges to a reconstruction's MAIN conclusion vs a target's PREMISES — adding a bridge step as new main conclusion silently ungrounds existing attack edges. Therefore: when extending an argument's final inference, re-run alignment-validate immediately and prefer restructuring over appending.
- 2026-12-17 · The annotation schema supports only intra-file relations; cross-file dialectic lives on the map only. Therefore: don't ask the annotator to wire cross-document edges; check map grounding instead.

## Tooling and method feedback

- 2026-12-17 · annotator · costly
  - situation: annotation items (arguments/claims) have no per-item comment/description field; implicit/attributed-claim notes must go into the parent section's summary.
  - workaround: status notes in the section summary.
  - suggestion: allow an optional `comment?` on non-section items in `method/schemas/annotation.cue`.
- 2026-12-17 · annotator · costly
  - situation: sibling argument items cannot share or nest spans; only non-overlapping adjacent subspans are schema-legal for splitting one span into two arguments.
  - suggestion: document the subspan-split pattern in `method/guidelines/annotation.md` §3.
- 2026-12-17 · reconstructor · nice-to-have
  - situation: `reconstruction-lint`/`validate` did not flag a premise number reused both as inference source and inferred statement (caught only by reading); a duplicate/renumber check is missing.
  - suggestion: add a lint check for reused or out-of-order premise numbers; note the strict-insertion renumbering constraint in `validate-inferences`/`formalize-smtlib`.
- 2026-12-17 · reconstructor · nice-to-have
  - situation: `just reconstruction-validate <Title with spaces>` splits the ARG on spaces and silently validates multiple files.
  - suggestion: document exact-title matching or quoting for per-argument recipes.
- 2026-12-17 · reconstructor · nice-to-have
  - situation: Z3 relation-check semantics (support = entailment via `assert (and S (not T))`; attack = joint unsatisfiability) is undocumented for read-protected roles; had to probe empirically.
  - suggestion: one-line semantics note in `formalize-smtlib` or `validate-inferences`.
- 2026-12-17 · reconstructor · nice-to-have
  - situation: `method/schemas/` is read-protected; the `_implicitIsPremise` CUE constraint had to be reverse-engineered from validator messages and `work/tmp/map.json`.
  - suggestion: grant read access to `method/schemas/` for content roles, or document the constraints.
- 2026-12-17 · governance-steward · nice-to-have
  - situation: `just annotation-lint` is not in the governance-steward's recipe list, so it could not verify a spec change affecting annotations.
  - suggestion: grant annotation-lint to governance-steward.
- 2026-12-17 · review-lead · nice-to-have
  - situation: `just map-export` produces an image this model cannot view; the review fell back to `map-inspect` (sufficient).
  - suggestion: an additional text/SVG export would let image-less reviewers use the map view.
- 2026-12-17 · review-lead · nice-to-have
  - situation: no recipe lists unlabeled statements or attributes exported `[Untitled N]` nodes to source files; comment-line counts are not broken down per file.
  - suggestion: add an unlabeled-statement listing and per-file comment stats to `reconstruction-stats`/review tooling.
- 2026-12-17 · review-lead · nice-to-have
  - situation: first critique-caa delegation produced a placeholder-only file; retry with the expected section structure fixed it.
  - suggestion: `critique-caa` should require filled sections before returning.
- 2026-12-17 · mapper/annotator · nice-to-have
  - situation: `just file-grep` rejects some escaped regexes (e.g. `\)` behaves unexpectedly; `->`/`+>` alternation refused even escaped).
  - workaround: simpler patterns or directory-wide greps.
  - suggestion: document supported regex escapes in the recipe help.

<!--
Feature requests for the boilerplate (toolkit, recipes, skills, guidelines,
agent permissions), collected from the agents' "Tooling feedback" reports
(invariants §3) and harvested by the boilerplate maintainer after a run.
Not for this project's spec or constraints (those go to the
governance-steward). One entry per issue, newest first; merge duplicates.
Format:
- date · reporting role · impact (blocking | costly | nice-to-have)
  - situation: what blocked or was cumbersome (recipe/skill, case, error id)
  - workaround: what was done instead, or "none"
  - suggestion: the improvement that would have helped
-->
