# Anisketch 3.1 Alpha — Mangaka-Hand Illustration Engine

> **Alpha release · Experimental workflow · Evidence-first quality control**
>
> Anisketch creates manga and anime illustrations by authoring individual pen strokes into a structured ledger, then rendering that ledger into editable vector artwork. Version 3.1 Alpha adds adaptive project setup and a continuous vision-language-model (VLM) verification and stroke-level repair workflow.

Anisketch is not a text-to-image wrapper. The visible artwork is authored as stroke and region geometry; a deterministic renderer converts that source into SVG and raster outputs. The ledger remains the source of truth throughout production.

## What is new in 3.1 Alpha

- **Continuous VLM verification loop:** render → mechanical checks → VLM inspection → evidence-based defect triage → targeted repair → fresh render → re-inspection.
- **No bypass for failed gates:** a batch marked `FAIL` or `NOT_VERIFIED` cannot advance as if it had passed.
- **Stroke-level repair:** confirmed defects are traced to responsible stroke IDs or to an upstream construction cause; repairs are recorded against a new render revision.
- **Two clean final reviews:** final acceptance requires two consecutive clean VLM reviews of the same unchanged render hash. Any repair resets the counter.
- **Adaptive onboarding:** a branching questionnaire creates a project brief and `anisketch.json` configuration.
- **Validated project configuration:** render settings and safe tool-profile overrides can be customized without changing the v3 stroke-ledger contract.
- **Modern anime craft guidance:** practical guidance supplements the manga craft-card library.

See [`docs/CONTINUOUS-VLM-REPAIR-LOOP.md`](docs/CONTINUOUS-VLM-REPAIR-LOOP.md) for the gate contract and audit-record requirements.

## Core principles

1. **One record per pen pull or filled region.** `strokes.jsonl` stores geometry, tool, pressure, order, z-depth, seed and source-card references.
2. **The ledger is authoritative.** SVG, PNG and WEBP are derived outputs; they are not edited as a substitute for fixing the ledger.
3. **Deterministic rendering.** The same ledger, tool profiles, renderer version and seeds are expected to produce the same output bytes.
4. **Preview before production.** A rough preview is rendered and shown for user approval before finished stroke batches, unless the user explicitly waives review.
5. **Small, gated batches.** The workflow limits ordinary batches to 10 strokes and focal batches touching faces, eyes or hands to 4 strokes.
6. **Evidence over claims.** A check that was not run is `NOT_VERIFIED`; missing VLM capability cannot be represented as a clean visual review.
7. **Original work.** Do not trace existing manga or reproduce a named mangaka's identifiable expression. General techniques may be studied; specific protected expression may not be copied.

## How it works

```mermaid
flowchart TD
    A[Brief and adaptive onboarding] --> B[Research relevant craft cards]
    B --> C[Create rough preview]
    C --> D{User approves?}
    D -- No --> C
    D -- Yes --> E[Build construction and composition]
    E --> F[Author a small stroke batch]
    F --> G[Render complete ledger revision]
    G --> H[Mechanical checks and regression audit]
    H --> I[VLM inspection of fresh crops]
    I --> J[Cross-check findings against pixels, ledger and craft rules]
    J --> K{All applicable gates pass?}
    K -- No --> L[Repair responsible strokes or upstream construction]
    L --> G
    K -- Yes --> M{More batches?}
    M -- Yes --> F
    M -- No --> N[Full-resolution final review]
    N --> O{Two consecutive clean reviews on same hash?}
    O -- No --> L
    O -- Yes --> P[Package SVG, raster, ledger, replay and audit records]
```

### Continuous quality loop

Each batch is reviewed against the same render revision. Mechanical checks cover ledger validity, raster integrity, image metrics and unintended regression. VLM review examines the overall composition, relevant focal regions and a tile sweep using fresh crops. Findings are cross-checked against the rendered pixels, source geometry and applicable craft cards before they are accepted or dismissed.

A confirmed defect should be repaired at the smallest responsible unit—usually one or more stroke IDs. If the cause is structural, reopen the relevant construction pass and revalidate dependent regions. After every repair, create a new render and repeat the required checks. Do not reuse stale crops or scores.

**“Until perfect” means until every applicable acceptance criterion passes with recorded evidence; it is not a claim of mathematical perfection.** If a required capability is unavailable or progress is blocked, report the artifact as `INCOMPLETE` / `NOT_VERIFIED`, show the remaining defects and explain the blocker.

## Illustration pipeline

```text
brief + craft research
  → rough preview + user approval
  → construction / gesture / landmarks
  → background layout + perspective
  → back-to-front inking (focal region last)
  → spot blacks
  → hatching / crosshatching / kakeami
  → screentone / gradation / tone scraping
  → white correction + effects + paper finish
  → final mechanical and visual review
  → deliver artwork and provenance files
```

Supported working modes in the skill include:

- `manga-bw` — line art, spot blacks, hatching, screentone and optional 1-bit finish.
- `anime-color` — hand-authored line art, color flats and hard cel shadows.
- `quick-sketch` — pencil or blue-pencil construction-focused output.

## Repository map

| Path | Purpose |
|---|---|
| `skills/anisketch/SKILL.md` | Main agent workflow and operating rules |
| `skills/anisketch/references/quality-checklist.md` | Mode-aware quality gates |
| `skills/anisketch/references/stroke-workflow.md` | Batch production and repair workflow |
| `docs/CONTINUOUS-VLM-REPAIR-LOOP.md` | VLM state flow, acceptance rules and audit contract |
| `docs/MODERN-ANIME-TIPS.md` | Modern anime drawing guidance |
| `docs/QUESTIONNAIRE.md` | Onboarding questions and configuration mapping |
| `strokes/schema.json` | Stroke-ledger schema v3.0 |
| `tools/*.json` | Pencil, G-pen, maru-pen, ruler, spot and correction tool profiles |
| `scripts/ink_render.py` | Deterministic ledger-to-SVG/raster renderer |
| `scripts/ledger.py` | Stroke-ledger authoring and patch operations |
| `scripts/render_pass.py` | Batch rendering, checks and pass logging |
| `scripts/vlm_review.py`, `scripts/critique_crops.py` | Visual review and crop preparation |
| `scripts/audit_strokes.py`, `scripts/audit_render.py`, `scripts/lint_rules.py` | Source and raster audits |
| `scripts/doctor.py` | Host capability probe |
| `scripts/onboard.py`, `config/` | Adaptive onboarding and validated project settings |
| `scripts/replay.py` | Stroke-order replay from the ledger |
| `recipes/` | Seeded geometry helpers for common forms and materials |
| `references/knowledge/cards/` | Craft knowledge cards and source references |
| `examples/` | Calibration sheet and benchmark source projects |
| `tests/` | Automated test suite |

## Requirements and capability detection

Anisketch is designed for a Python environment. The exact renderer, raster, animation and VLM capabilities depend on the host. Do not assume that every optional output or review adapter is available.

Run the environment doctor first:

```bash
python3 scripts/doctor.py
```

It probes the actual environment and writes a `doctor-report.json` containing detected modules, binaries, renderer paths and available capabilities. Treat that report as authoritative for the machine running the plugin. In particular, VLM review requires a configured and usable vision channel; the presence of the adapter script alone does not prove that a review was performed.

## Quick start

Run these commands from the repository root:

```bash
# 1. Inspect this environment
python3 scripts/doctor.py

# 2. Create a project folder, brief and project configuration
python3 scripts/onboard.py --out ./my-art/anisketch.json

# 3. Author strokes into ./my-art/strokes.jsonl
#    Ensure ./my-art/meta.json describes the canvas and layers.

# 4. Render the project
python3 scripts/ink_render.py ./my-art --config ./my-art/anisketch.json

# 5. Generate a stroke-order replay
python3 scripts/replay.py ./my-art --animate

# 6. Run the automated tests
python3 -m pytest tests/ -q
```

The onboarding script creates a reviewable brief, project configuration, initial metadata and an empty stroke ledger. Review the generated files before authoring. The renderer can also discover `anisketch.json` in the project directory; an explicit `--config` path may be supplied. Command-line options take precedence over project configuration.

For the full agent-led drawing procedure, follow [`skills/anisketch/SKILL.md`](skills/anisketch/SKILL.md). The command sequence above is a technical quick start, not a replacement for preview approval or quality gates.

## Project configuration

The default configuration is in [`config/default.json`](config/default.json), with its validation schema in [`config/schema.json`](config/schema.json). Settings include:

- style mode, visual direction, detail tier, composition and palette;
- canvas width, supersampling, render stage and output options;
- preview approval and per-batch quality-gate requirements;
- continuous VLM repair-loop requirements and final clean-review count;
- safe per-tool profile overrides.

Configuration must not silently change the stroke-ledger schema or bypass preview approval, batch gates or final verification rules. Unsupported keys and invalid values should be rejected.

## Output files

A completed project may include:

- `strokes.jsonl` — authoritative stroke ledger;
- `meta.json` and `anisketch.json` — artwork metadata and project configuration;
- editable per-stroke `SVG`;
- `PNG` and/or `WEBP` raster output when the host supports rendering/encoding;
- `replay.html` and optional animated `WEBP` / `MP4`;
- `pass-log.jsonl` — render and batch history;
- `quality-loop.jsonl` — VLM inspection, defect triage, repair and verdict history;
- metrics, audit reports and a review sheet.

If rasterization, animation or VLM review is unavailable, deliver only the outputs that were actually produced and state what remains unverified.

## Alpha status and known limitations

Anisketch 3.1 Alpha is an experimental release. The workflow and acceptance contract are stricter than the evidence currently available for the benchmark artwork. In particular:

- The included benchmark review sheets record visual defects and incomplete ship-gate status; the benchmark artwork should not be described as production-perfect.
- Blind human review is recorded as pending / not verified in the accompanying report.
- The documented benchmark review used a single VLM channel; independent multi-model visual validation is not established by the included evidence.
- The full two-clean-round final protocol and per-batch VLM inspection were not completed for every historical benchmark run. The continuous loop is the 3.1 workflow requirement, not proof that all earlier benchmark outputs already passed it.
- VLM availability and reliability depend on the host. If the vision channel is unavailable, the visual gate must remain `NOT_VERIFIED` and completion must be blocked.
- Passing mechanical tests does not establish artistic quality. Anatomy, composition, line quality and visual integration still require evidence-based review.

The package's `tests/test-evidence.txt` records **31 passed** for the included automated test run. This is a software test result, not an artistic-quality score or a claim that all VLM gates passed. Re-run the tests in your own environment and inspect the doctor report before relying on optional capabilities.

## Versioning

- **Documentation/release label:** 3.1 Alpha
- **Plugin manifest version in this package:** `3.1.0`
- **Stroke-ledger schema:** `3.0`

The Alpha label describes the release maturity; it does not change the manifest version or ledger schema.

## License and attribution

The plugin code is distributed under the MIT license as stated in the package metadata. Review [`NOTICE.md`](NOTICE.md) for third-party technique references, source provenance and content-use notes before redistributing or building derivatives.

## Contributing and reporting issues

When reporting a bug, include (where possible):

1. the operating system and Python version;
2. the `doctor-report.json` output;
3. the smallest reproducible project (`meta.json`, relevant `strokes.jsonl`, tool profile and config);
4. the command used and complete error output;
5. the render hash, pass log and quality-loop record if the issue concerns visual verification.

Do not include private artwork or credentials unless you intend to share them publicly.

---

**Anisketch 3.1 Alpha — draw deliberately, verify continuously, and report honestly.**
