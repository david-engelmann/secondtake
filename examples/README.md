# Examples

Four committed files under `examples/` exercise deterministic matched-pair comparison and live judge transport:

- [`before/session.json`](before/session.json): Validated `flighttape` `1.0` tape before a setup change (`input_tokens: 150`, `output_tokens: 50`).
- [`after/session.json`](after/session.json): Matched `flighttape` `1.0` tape on the same first user prompt after the change (`input_tokens: 150`, `output_tokens: 40`).
- [`registration.json`](registration.json): Pre-registered change declaration (`{"change": "new system prompt", "date": "2026-01-01"}`).
- [`jev_call_example.py`](jev_call_example.py): Reference `JEV_CALL` connector script speaking the three-call `--state` / `--labels` / `--question-type score` `jev-1.13.0` envelope expected by `--judge live`.

## Run the Deterministic Comparison

From the repository root after `cargo build`:

```sh
./target/debug/secondtake compare examples/before examples/after --registration examples/registration.json
```
