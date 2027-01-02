# Secondtake Documentation

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/lockup-dark.svg">
    <img src="media/lockup-light.svg" alt="secondtake" width="760">
  </picture>
</p>

Welcome to the documentation suite for `secondtake`, the matched-pair regression watch for AI agent setup changes (`AGENTS.md` edits, prompt changes, model switches, harness upgrades).

## Documentation Index

| Document | Audience | Contents |
| :--- | :--- | :--- |
| [Operator & Integrator Guide](GUIDE.md) | Prompt & eval engineers | Installation, `compare` CLI, registration schema, Canonical Form 1 task-key pairing, JEV live/replay judge |
| [Examples](../examples/README.md) | Operators | Shipped before and after tapes, the registration, the compare command with captured output, and the reference live-judge script |
| [Technical Architecture](ARCHITECTURE.md) | Systems engineers & contributors | Four-axis behavioral scoring, margin bands, one-regression decision card, write-isolation guard |
| [Wire Formats & Schemas](FORMATS.md) | Integrators & CI authors | `registration.json` input fields, `comparison.json` output members, `judgments.json` replay file and live connector |
| [Ecosystem Comparison](COMPARISON.md) | Evaluators & leads | How `secondtake` differs from general eval frameworks (Promptfoo, Braintrust, Inspect) and `flighttape compare` |
| [Performance & Scale](PERFORMANCE.md) | Infrastructure teams | Measured benchmarks up to `500` tapes / `250` matched pairs (`138.57 ms`, `3,608` tapes/sec) |
| [Frequently Asked Questions](FAQ.md) | All users | Pre-registration rationale, `ambiguous` vs `unmatched` pairs, when the judge is consulted |

## Machine-Readable Contracts

- Schemas: [`../schema/registration.schema.json`](../schema/registration.schema.json), [`../schema/judgments.schema.json`](../schema/judgments.schema.json), [`../schema/comparison.schema.json`](../schema/comparison.schema.json)
- Runnable Examples: [`../examples/README.md`](../examples/README.md), [`../examples/before/`](../examples/before/), [`../examples/after/`](../examples/after/), [`../examples/registration.json`](../examples/registration.json), [`../examples/jev_call_example.py`](../examples/jev_call_example.py)

## Distribution, Containers, Manual Page, and Reproducible Benchmarks

- **Unix Installer**: [`../install.sh`](../install.sh) (`curl -fsSL https://raw.githubusercontent.com/david-engelmann/secondtake/main/install.sh | sh`); the script resolves the latest GitHub release and installs its checksum-verified archive
- **Windows PowerShell Installer**: [`../install.ps1`](../install.ps1) (`irm https://raw.githubusercontent.com/david-engelmann/secondtake/main/install.ps1 | iex`); the script resolves the latest GitHub release and installs its checksum-verified archive
- **Manual Page**: [`../man/secondtake.1`](../man/secondtake.1) (`man ./man/secondtake.1`)
- **Container Image**: [`../Dockerfile`](../Dockerfile) (`docker build -t secondtake:local .`)
- **Reproducible Scale Benchmark**: [`../scripts/bench.py`](../scripts/bench.py) (`python3 scripts/bench.py`)

No GitHub release has been published yet; the first release follows the launch release sequence, so until it lands the one-line installers have no archive to fetch.
