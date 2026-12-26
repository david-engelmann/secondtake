# Examples

The repository ships one before tape, one after tape, a registration, and a reference call script.

- [`before/session.json`](before/session.json): a flighttape 1.0 tape recorded before a setup change (`input_tokens: 150`, `output_tokens: 50`)
- [`after/session.json`](after/session.json): the matched tape on the same first user prompt after the change (`input_tokens: 150`, `output_tokens: 40`)
- [`registration.json`](registration.json): the registered change, `{"change": "new system prompt", "date": "2026-01-01"}`. Margins and the pair floor may be omitted. The tool then uses the defaults in the [operator guide](../docs/GUIDE.md) (`cost_pct` 10, `time_pct` 10, `rework_per_pair` 1, `rescue_points` 5, `min_pairs` 1)
- [`jev_call_example.py`](jev_call_example.py): a reference `JEV_CALL` script for `--judge live`. This tree does not ship a one-regression tape set, so the script is for wiring a live judge, not for a second canned proposal

## Compare the shipped tapes

From the repository root, build the binary first.

```sh
cargo build
```

Then compare the two tape sets and read the verdict lines.

```sh
./target/debug/secondtake compare examples/before examples/after --registration examples/registration.json -o comparison.json
grep -E '"(regressions|proposal)"' comparison.json
```

```
  "regressions": [],
  "proposal": "keep",
```

The after tape spent fewer tokens on the same task and nothing else moved past its margin, so no measure regressed and the proposal is keep. No model was asked, since the deterministic rule settles every case outside the one-regression band.

Without `-o`, the same document prints to stdout in full.

## The refused output path

The tool refuses an output inside either tape set.

```sh
./target/debug/secondtake compare examples/before examples/after --registration examples/registration.json -o examples/before/out.json
```

```
error, secondtake writes nothing inside the tape sets it reads
```

The refusal prints to stderr and the command exits 1, having written nothing.
