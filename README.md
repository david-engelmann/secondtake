<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/lockup-dark.svg">
    <img src="docs/media/lockup-light.svg" alt="secondtake" width="780">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/david-engelmann/secondtake/actions/workflows/ci.yml"><img src="https://github.com/david-engelmann/secondtake/actions/workflows/ci.yml/badge.svg" alt="ci"></a>
  <a href="https://github.com/david-engelmann/secondtake/actions/workflows/clean-install.yml"><img src="https://github.com/david-engelmann/secondtake/actions/workflows/clean-install.yml/badge.svg" alt="clean-install"></a>
  <a href="https://github.com/david-engelmann/secondtake/actions/workflows/docs.yml"><img src="https://github.com/david-engelmann/secondtake/actions/workflows/docs.yml/badge.svg" alt="docs"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-emerald.svg" alt="MIT License"></a>
</p>

# secondtake

The regression watch for setup changes: traces from before and after any change, matched by task class and compared on cost, time, rework, and rescue rate, ending in a keep, tune, or revert proposal with the numbers attached.

Secondtake compares two sets of flighttape tapes, the runs recorded before a setup change and the runs recorded after it. A change is registered by hand, with its date, before any measurement is claimed. The tool matches the tapes by task, compares each pair on cost, time, rework, and rescue rate, and prints one document carrying the pairs, the aggregates, and a single proposal. Where exactly one measure regresses, a decision model judges the comparison from a deterministic card, and its choice stands only at the confidence the document states.

## Run it in 30 seconds

The repository ships one before tape, one after tape, and a registration under examples/. From a checkout, build the binary first.

```sh
cargo build
```

Then compare the two tape sets and read the verdict lines.

```console
$ ./target/debug/secondtake compare examples/before examples/after --registration examples/registration.json -o comparison.json
$ grep -E '"(regressions|proposal)"' comparison.json
  "regressions": [],
  "proposal": "keep",
```

The after tape spent fewer tokens on the same task and nothing else moved past its margin, so no measure regressed and the proposal is keep. No model was asked, since the deterministic rule settles every case outside the one-regression band.

<p align="center">
  <img src="docs/media/money-shot.gif" alt="secondtake compare CLI capture" width="880">
</p>

## What it covers and what it does not

| Secondtake does | Secondtake does not |
| --- | --- |
| Read two directories of flighttape tapes, from before and after one registered change | Record agent runs, which is flighttape's job |
| Pair tapes by task key and set aside unmatched, ambiguous, and unreadable tapes with the reason | Pair two runs of the same task arbitrarily when either side holds more than one |
| Compare each pair on cost, time, rework, and rescue rate against the margins in the required registration | Check when those margins were set, so registering them before measuring is left to the operator |
| Propose keep, tune, revert, or abstain, and print the rule that reached it | Apply, roll back, or edit the setup change itself |
| Ask a judge only when exactly one measure regresses, from recorded answers or a live call script | Ship the live call script, which is named by JEV_CALL and kept outside this repository |
| Write one comparison document to stdout or atomically to a file | Write anything inside the tape sets it reads |

## Related tools

| Tool | What it covers |
| --- | --- |
| [flighttape](https://github.com/david-engelmann/flighttape) | Records the agent run itself as one canonical `1.0` tape of events, tool calls, spend, timings, and outcome |
| [touchstone](https://github.com/david-engelmann/touchstone) | Tracks each proposed setup change as a registered experiment with a keep, kill, or rerun verdict |
| [retroforge](https://github.com/david-engelmann/retroforge) | Turns multi-session flight tapes into proposed setup hunks across rules, hooks, and rosters |
| [unheard](https://github.com/david-engelmann/unheard) | Scores standing instructions by observed obedience across runs |
| [bluepencil](https://github.com/david-engelmann/bluepencil) | Strikes ignored rules, rewrites misread ones, and promotes buried ones with quoted receipts |
| [onrecord](https://github.com/david-engelmann/onrecord) | Keeps cross-session claims with their evidence receipts and supersession chains |
| [tetlock](https://github.com/david-engelmann/tetlock) | Records pre-action expectations and grades them against what happened |
| [muda](https://github.com/david-engelmann/muda) | Meters monthly Git rework back to the commit that caused it |
| [impatient-programming](https://github.com/david-engelmann/impatient-programming) | States the ten engineering principles and executable document guard governing the line |
| [badbatch](https://github.com/david-engelmann/badbatch) | Lists every artifact downstream of a bad run so it can be recalled |
| [paperproof](https://github.com/david-engelmann/paperproof) | Checks an agent's work report against the evidence it cites |
| [recognitio](https://github.com/david-engelmann/recognitio) | Pulls a pull request or commit range into one verified review packet |

<p align="center">
  <img src="docs/media/retrospective-arc.svg" alt="Retrospective Line ten-repository architecture" width="900">
</p>

## Architecture

<p align="center">
  <img src="docs/media/architecture.svg" alt="secondtake four-axis evaluation architecture" width="900">
</p>

## Performance

<p align="center">
  <img src="docs/media/benchmark-chart.svg" alt="secondtake benchmark profile" width="900">
</p>

Measured on a GitHub-hosted `ubuntu-latest` runner (`AMD EPYC 7763`, `--release`, `744.4 KiB` stripped thin-LTO binary). Details in [docs/PERFORMANCE.md](docs/PERFORMANCE.md):

| Matched Pairs | Total Tapes Scored | `compare` Latency (`-o`) | Throughput |
| ---: | ---: | ---: | ---: |
| `25` | `50` | `15.36 ms` | `3,255 tapes/s` |
| `100` | `200` | `56.51 ms` | `3,539 tapes/s` |
| `250` | `500` | `138.57 ms` | `3,608 tapes/s` |

## Documentation

The [docs index](docs/README.md) and [searchable handbook](https://david-engelmann.github.io/secondtake/) list every guide. The [operator guide](docs/GUIDE.md) covers the compare command, the registration file, task-key pairing, and the judge. [Wire formats](docs/FORMATS.md) and the JSON schemas under [schema/](schema/) describe each input and the comparison document. [Architecture](docs/ARCHITECTURE.md), [performance](docs/PERFORMANCE.md), [examples](examples/README.md), [comparison with other tools](docs/COMPARISON.md), and the [FAQ](docs/FAQ.md) cover the rest.

## Install

The install needs Git and a Rust toolchain.

```sh
git clone https://github.com/david-engelmann/secondtake.git
cd secondtake
export CARGO_HOME="$PWD/.cargo-home"
export PATH="$CARGO_HOME/bin:$PATH"
cargo install --path .
```

Building fetches the flighttape crate at the revision pinned in Cargo.toml. The command builds the crate in release mode and installs the secondtake binary into the scratch Cargo home's bin directory.

Live judgment runs through a call script named by the JEV_CALL environment variable. The script is not shipped with this repository.

## Quickstart

The smallest complete run built by hand uses the synthetic tape the test suite ships. The sed step writes the after tape with its recorded output tokens lowered, so the comparison has a difference to report.

```
mkdir -p demo/before demo/after
cp tests/fixtures/tape_synthetic.json demo/before/session.json
sed 's/"output_tokens": 50/"output_tokens": 40/' tests/fixtures/tape_synthetic.json > demo/after/session.json
printf '%s\n' '{"change": "new system prompt", "date": "2026-01-04"}' > demo/registration.json
secondtake compare demo/before demo/after --registration demo/registration.json -o demo/comparison.json
grep '"proposal"' demo/comparison.json
```

The grep step prints the proposal line.

```
  "proposal": "keep",
```

## Usage

Run without an output flag, the comparison document prints to stdout in full. This is the quickstart run, printed rather than written.

```
secondtake compare demo/before demo/after --registration demo/registration.json
```

```json
{
  "registration": {
    "change": "new system prompt",
    "date": "2026-01-04",
    "margins": {
      "cost_pct": 10,
      "time_pct": 10,
      "rework_per_pair": 1,
      "rescue_points": 5
    },
    "min_pairs": 1
  },
  "matching_rule": "tapes match by task key: the canonical form 1 digest of the text of the first main-chain user message",
  "proposal_rule": "abstain for insufficient evidence below the pair floor; keep when no measure regresses past its margin, revert when two or more do; in the one-regression band a configured judge's choice stands at confidence 0.6 or better, abstains below it, and an unavailable judge leaves the tune standing; a measure with no usable pairs neither regresses nor clears",
  "before": {
    "tapes_read": 1,
    "tapes_scored": 1,
    "excluded": []
  },
  "after": {
    "tapes_read": 1,
    "tapes_scored": 1,
    "excluded": []
  },
  "pairs": [
    {
      "key": "ac3c7df17a5e22f85e9abf290bc06aaca93c4453865519797dab9b7e4954104f",
      "before": {
        "cost": 200,
        "time_seconds": 60.0,
        "rework": 0,
        "rescued": false,
        "has_error": false
      },
      "after": {
        "cost": 190,
        "time_seconds": 60.0,
        "rework": 0,
        "rescued": false,
        "has_error": false
      },
      "before_file": "session.json",
      "after_file": "session.json",
      "deltas": {
        "cost": -10,
        "time_seconds": 0.0,
        "rework": 0
      }
    }
  ],
  "aggregates": {
    "pairs": 1,
    "cost": {
      "before_mean": 200.0,
      "after_mean": 190.0,
      "pairs_counted": 1,
      "delta_pct": -5.0
    },
    "time": {
      "before_mean": 60.0,
      "after_mean": 60.0,
      "pairs_counted": 1,
      "delta_pct": 0.0
    },
    "rework": {
      "before_mean": 0.0,
      "after_mean": 0.0,
      "pairs_counted": 1,
      "delta": 0.0
    },
    "rescue": {
      "before_rate": null,
      "after_rate": null,
      "before_denominator": 0,
      "after_denominator": 0
    }
  },
  "unmatched": {
    "before": [],
    "after": []
  },
  "ambiguous": [],
  "unmatchable": [],
  "regressions": [],
  "proposal": "keep",
  "judgment": {
    "status": "not_consulted",
    "reason": "the deterministic rule is conclusive"
  }
}
```

With `-o`, the same document lands in a file instead, written atomically beside its target and renamed into place. The tool refuses an output inside either tape set, and an output naming the registration or a judgments file it reads.

```
$ secondtake compare demo/before demo/after --registration demo/registration.json -o demo/before/out.json
error, secondtake writes nothing inside the tape sets it reads
```

The refusal prints to stderr and the command exits 1, having written nothing.

Judgment rides on every document in its own section. Below the registration's pair floor the proposal is abstain for insufficient evidence, reached deterministically. With no regression the proposal is keep, and with two or more it is revert, again with no model consulted. Only in the one-regression band is a judge asked. Pass `--judge` with the path of a judgments file to replay recorded answers, or `--judge live` with the JEV_CALL environment variable naming the connector call script to ask the model. A judged choice stands at confidence 0.6 or better. Below that, or when the judge abstains, the proposal is abstain with the answers recorded on the document. A judge that cannot answer leaves the deterministic tune standing, marked unavailable.

## Status

The compare command is complete for its scope and is held to the Python it replaced by a differential harness over synthetic tape sets.

## License

MIT. See LICENSE.
