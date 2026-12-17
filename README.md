<div align="center">

<img src="docs/assets/logo.png" alt="Argunauts logo" width="120"/>

# Argunauts: Abitur — G8 or G9? (bpb Netzdebatte, 2018) — Systematic CAA

[![ci](https://github.com/ggbetz/caa-netzdebatte-g9-vs-g8/actions/workflows/ci.yml/badge.svg)](https://github.com/ggbetz/caa-netzdebatte-g9-vs-g8/actions/workflows/ci.yml)
[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)
[![Open in GitHub Codespaces](https://img.shields.io/badge/open%20in-Codespaces-24292f?logo=github)](https://codespaces.new/ggbetz/caa-netzdebatte-g9-vs-g8)
[![Built with argunauts-starter](https://img.shields.io/badge/built%20with-argunauts--starter-6f42c1)](https://github.com/debatelab/argunauts-starter)
[![View in argunauts-atlas](https://img.shields.io/badge/view_in-argunauts--atlas-3e8eaf)](https://debatelab.github.io/argunauts-atlas/caa/ggbetz-caa-netzdebatte-g9-vs-g8-showcase-1/)

</div>

## About this repository

A systematic comprehensive argumentation analysis (CAA) of the German debate on how long the *Gymnasium* should take: eight years to the *Abitur* (G8, the "Turbo-Abitur") or nine (G9). The corpus is the online debate [*Abitur: G8 oder G9?*](https://www.bpb.de/) in the *Netzdebatte* of the German Federal Agency for Civic Education (bpb.de, 2018): a pro and a contra piece, plus a background article. Built with the [argunauts-starter template](https://github.com/debatelab/argunauts-starter).

<details>
<summary><b>The debate.</b> Kristin Haug argues that G8 should be kept and improved instead of reversed; Jan Marcus argues that G8 has clear disadvantages and few benefits. A background article by Isabell van Ackeren sets out the history and the evidence. Three German Markdown transcriptions, about 2,540 words in all.</summary>

- [`g8g9-2-haug-pro-g8.md`](corpus/g8g9-2-haug-pro-g8.md): Kristin Haug, *Wir dürfen G8 nicht aufgeben* (Pro G8), bpb.de, 24 April 2018; 755 words.
- [`g8g9-3-marcus-contra-g8.md`](corpus/g8g9-3-marcus-contra-g8.md): Prof. Jan Marcus, *G8 hat klare Nachteile* (Contra G8), bpb.de, 3 July 2018; 433 words.
- [`g8g9-1-van-ackeren-hintergrund.md`](corpus/g8g9-1-van-ackeren-hintergrund.md): Isabell van Ackeren, *Vom G8 zum G9 und zurück?* (Hintergrund), bpb.de, 11 July 2018; 1,351 words. Context only: it is not annotated, mapped or reconstructed (see *Setup*).

All three appeared in bpb.de's *Die Netzdebatte: Abitur: G8 oder G9?* under CC BY-SA 3.0 DE. Each transcription keeps the title, a byline line with source and licence, the lead, the section headings and the footnotes.

- *Pro G8 (Haug):* G8 works in the East German states and leaves students no worse prepared for university; its stress is bearable and teaches time management. Returning to G9 is costly and fragments the school system; the money is better spent improving G8 curricula and all-day schools.
- *Contra G8 (Marcus):* G8 was introduced for economic reasons that do not hold up: German graduates compete well anyway, and much of the saved year is lost to repeated grades and later university starts. Meanwhile G8 brings more stress, less free time, slightly worse grades and widespread dissatisfaction.

</details>

<details>
<summary><b>Setup.</b> The <i>systematic</i> profile, tailored in onboarding: the background text is context only, every mapped argument is reconstructed and formalized, at fine scale and high precision throughout. The map's colours show pro and contra.</summary>

The spec is [`work/spec.md`](work/spec.md); decisions and the principal's answers are recorded in the [project charter](work/rfcs/0000-project-charter.md). Changes from the profile defaults:

```diff
-formalize: selected
+formalize: all

 *Scope of Annotations*
-- All primary texts shall be covered.
+- The position texts of the corpus shall be covered (Haug, Marcus).
+- The background text (van Ackeren) is not covered by the CAA: it carries no argument or claim annotations, and it is not mapped or reconstructed. Agents may consult it to clarify ambiguities and to identify implicit premises of the position texts.

 *Scope of Argument Map*
+- The coverage target is the whole covered corpus: both position texts are analysed as one target, feeding into a single, connected map.

 *Scope of Logical Reconstructions*
-- Main arguments in argument map are logically reconstructed.
-- Auxiliary arguments in map that are judged to be of minor relevance do not have to be reconstructed in standard form.
+- All arguments in the argument map are logically reconstructed in standard form.

 *Scale of Argument Map*
-- More coarse-scale mapping and higher level of aggregation is permitted for other arguments.
+- All mapped arguments are represented at fine scale.

 *Scale of Logical Reconstruction*
-- Fine-scale analysis is required for select key arguments, with intermediate conclusions where appropriate, and consistent formalizations.
+- Fine-scale analysis is required for all reconstructed arguments, with intermediate conclusions where appropriate, and consistent formalizations.

 *Exactness of Logical Reconstructions*
-- High precision analyses for select key arguments are required, with careful formalizations and precisely worded gists, premises, and conclusions.
+- High precision analyses are required for all reconstructed arguments, with careful formalizations and precisely worded gists, premises, and conclusions.

+## Map Colours
+The argument map colours show pros and cons: whether an argument supports (pro) or attacks (contra) the central claims of the debate.
```

</details>

<details>
<summary><b>Results.</b> Complete run: all checks pass and all milestones are closed. The map has two central claims (pro and contra G8), 16 arguments and 27 claims; all 16 arguments are reconstructed, formalized and checked with Z3. One unattended run with GLM-5.3-Flash and GLM-5.3, about 45 minutes.</summary>

`just all-validate` passes (0 errors, 0 warnings), all milestones in [`work/plan.md`](work/plan.md) are closed, and the review-lead judged the spec met.

- **Structure.** Two central claims, *[Pro-G8 These]* (Haug: keep and improve G8) and *[Contra-G8 These]* (Marcus: pronounced disadvantages, minor advantages) ([RFC 0001](work/rfcs/0001-central-claims-and-interpretive-choices-m3.md), [RFC 0002](work/rfcs/0002-review-decisions-m7-opposition-compatibility-contributory-plus-edges-factive-rationales.md)). Haug's nine arguments support her thesis; Marcus attacks the reform's economic rationale and argues that its disadvantages outweigh its advantages.
- **Size.** The [map](work/reconstructions/map.argdown) has 16 arguments and 27 claims, 38 supports and 7 attacks, in one component. All 16 arguments are [reconstructed](work/reconstructions/arguments/) and formalized.
- **Run.** One unattended run (58 agent sessions, about 45 minutes): GLM-5.3-Flash at low effort for the workers, GLM-5.3 at medium effort for the project-manager and the review-lead; logs in [`runs/`](runs/).

Known weaknesses, measured against the spec's demand for high precision and fine scale:

- **An artificial link between the two sides.** The texts are independent op-eds, so the agents connected them through an invented shared premise, *[Erhebliche Belastung der G8-Schüler/-innen durch G8]*, which supports arguments on both sides. Haug concedes only that afternoon lessons are "anstrengend", and the node hides the real clash: her "trotzdem Zeit für Hobbys" against Marcus's "weniger Freizeit". Other claim-level clashes (study preparation vs. worse grades and fewer students going to university) are not mapped either: all 7 attacks sit in the economic cluster.
- **Blunt bridging premises.** Pro arguments reach the full policy thesis through their own implicit bridge premises, e.g. in *G8 funktioniert im Osten*: "Wenn eine Reform den Lernerfolg nicht benachteiligt, dann ist sie zu verbessern statt rückabzuwickeln." Such an argument entails the whole thesis by fiat, and the Z3 checks prove little. A finer reconstruction would let each argument conclude what its evidence supports (e.g. "G8 doesn't harm learning outcomes") and argue the step to the policy once.

</details>

[![Argument map of the G8/G9 debate](docs/assets/argument-map.svg)](docs/assets/argument-map.svg)

*Argument map rendered from [`work/reconstructions/main.argdown`](work/reconstructions/main.argdown) as SVG, with the Argdown pipeline behind `just map-export`. Filled nodes are arguments (orange: pro G8; purple: contra G8), white nodes claims; green arrows are supports, red arrows attacks.*

**Licence note.** The corpus texts were published by the German Federal Agency for Civic Education (bpb.de) under [CC BY-SA 3.0 DE](https://creativecommons.org/licenses/by-sa/3.0/de/), with authorship as given above. They are not covered by this repository's AGPL-3.0 licence. Showcase bundles attached to this repository's GitHub releases (the analysis in `work/` and the run logs in `runs/`) are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), except for the corpus text they quote, which remains under CC BY-SA 3.0 DE.

---

A team of AI agents that analyses the argumentation in your texts. You put source texts in `corpus/`; the agents produce, in `work/`:

1. **Annotations**: the texts divided into sections, arguments and claims, with the supports and attacks between them.
2. **An argument map** in [Argdown](https://argdown.org): which arguments there are and how they support or attack each other.
3. **Reconstructions**: each argument as premises and conclusion, formalized and checked for validity with Z3.

All three are cross-linked with each other and with the text. The method is *comprehensive argumentation analysis* (CAA). The [system overview](docs/overview.md) shows the parts in figures. Finished analyses are on the [Argunauts Atlas](https://debatelab.github.io/argunauts-atlas/).


## Quickstart

> [!TIP]
> **Setting up with an AI coding agent?** Point it to [docs/setup.md](https://raw.githubusercontent.com/debatelab/argunauts-starter/main/docs/setup.md).

### 1. Create your repository

*Use this template → Create a new repository* on GitHub, or:

```sh
gh repo create <name> --template debatelab/argunauts-starter --private --clone
cd <name>
```

### 2. Add your API key

```sh
cp .env.example .env
```

Write your key into `OPENROUTER_API_KEY` in `.env` ([OpenRouter](https://openrouter.ai), the default provider). Never commit `.env`.

Another provider: declare it in `models.yaml`, or in `models.local.yaml` (gitignored) to leave the committed file unchanged, and put its key in `.env` ([environment.md](docs/environment.md#models)).

### 3. Open the environment

Choose one. All three install the same tools ([environment.md](docs/environment.md)).

| Environment | You need | Open |
|---|---|---|
| GitHub Codespaces | a GitHub account | *Code → Codespaces → Create codespace*; do step 2 in its terminal |
| Devcontainer | Docker, VS Code | *Reopen in Container* |
| Devbox | [Devbox](https://www.jetify.com/devbox) | nothing extra |

Then, in a terminal at the repository root:

```sh
devbox shell
just env-doctor
```

The first `devbox shell` installs everything and takes a few minutes. `env-doctor` must report no errors; if it says `node_modules missing`, run `just env-setup` and check again.

`devbox shell` reads `.env` only when it starts. After changing `.env`, leave the shell (`exit`) and start it again.

### 4. Add your texts

1. Delete the sample texts: `rm corpus/varnholt-*.md`. Every `*.md` file in `corpus/` is analysed.
2. Add one Markdown file per document, `corpus/<name>.md`: the exact source text, one paragraph per line, a blank line between paragraphs, `#` headings for title and sections.
3. Normalize and check:

   ```sh
   just corpus-fix
   just corpus-lint
   just corpus-stats
   ```

Don't change the corpus after the analysis has started: annotations point into it.

### 5. Optional: tailor the spec

The shipped spec runs the *systematic* profile. To change it, see [Tailoring the spec](#tailoring-the-spec). Check with `just spec-validate`.

### 6. Run the analysis

In the devbox shell:

```sh
opencode run --agent project-manager "Run the comprehensive argumentation analysis of the corpus without asking the user."
```

A session can end before the analysis is complete. Run the same command again: the project-manager picks up from `work/plan.md`.

To keep going until the analysis is complete (at most 20 sessions in a [ralph loop](https://ghuntley.com/loop/)):

```sh
for i in $(seq 20); do
  opencode run --agent project-manager "Run the comprehensive argumentation analysis of the corpus without asking the user."
  just all-validate && ! grep -qE '^- \[[ ~]\] \*\*[MR][0-9]' work/plan.md && break
done
opencode service stop
```

The loop stops when `all-validate` passes and `work/plan.md` has no open milestone. `opencode service stop` ends opencode's background service.

### 7. Check the results

```sh
just all-validate
just all-stats
```

The analysis is complete when `all-validate` passes and `work/plan.md` has no open milestone (`- [ ]` or `- [~]`).

| Path | Contents |
|---|---|
| `work/plan.md` | Plan and milestones |
| `work/annotations/` | Annotated texts |
| `work/reconstructions/map.argdown` | Argument map |
| `work/reconstructions/arguments/` | Reconstructions and formalizations |
| `work/LESSONS_LEARNED.md` | Problems the agents ran into |

## The agents

| Agent | Does |
|---|---|
| project-manager | Plans the run and delegates; never edits artifacts |
| annotator | Synopsis and annotations |
| mapper | Argument map |
| reconstructor | Reconstructions and formalizations |
| review-lead | Runs the checks and reviews quality |
| governance-steward | Spec, project constraints, RFCs |
| research-assistant | Looks things up in the method, docs and on the web |
| onboarding | Tailors the spec with you (optional) |

Each agent may read and write only its own files and run only its own [recipes](docs/recipes.md). The rules all agents follow are in [invariants.md](method/guidelines/invariants.md).

## Tailoring the spec

`work/spec.md` describes the analysis to produce: scope, depth, rationality standard. It ships complete (the *systematic* profile), so you can skip this step. To change it, switch to the **onboarding** agent in opencode (Shift+Tab) before the analysis starts. It interviews you, writes the spec and records your answers in `work/rfcs/0000-project-charter.md`. Later changes go through the governance-steward as RFCs.

By default the governance-steward records breaking spec changes as RFCs in `work/rfcs/` and goes on without asking you. To approve them before they apply, set `approve_breaking_changes: true` in the front matter of `work/spec.md`; an unattended run then waits for you at each one.

## Repository

| Path | Contents |
|---|---|
| `corpus/` | Your source texts. The sample texts shipped here (`varnholt-*.md`, an exchange of op-eds on a congestion charge) are fictional, written as a test case for this template, released under CC0, and cite real studies. |
| `work/` | The analysis: spec, plan, annotations, reconstructions |
| `models.yaml` | LLM providers and models ([environment.md](docs/environment.md#models)) |
| `method/` | Guidelines, schemas, templates and a worked example ([index](method/index.md)) |
| `harness/` | The machinery: agent definitions (`agents/`) and skills (`skills/`), independent of the agent framework; the checks behind the recipes (`toolkit/`, [README](harness/toolkit/README.md)); the generator of the opencode config (`adapters/`, [adapters.md](docs/adapters.md)) |
| `justfile` | The [recipes](docs/recipes.md) |
| `docs/` | [System overview](docs/overview.md), environment, recipes, adapters, [contributing](docs/contributing.md), design RFCs |

## License

[GNU Affero General Public License v3.0](LICENSE)
