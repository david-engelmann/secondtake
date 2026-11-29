# Secondtake Performance & Scale Benchmarks

<p align="center">
  <img src="media/benchmark-chart.svg" alt="secondtake benchmark profile" width="920">
</p>

Measured with `scripts/bench.py` from a thin-LTO symbol-stripped `--release` build (binary `742.5 KiB`, 760,272 bytes) on a GitHub-hosted `ubuntu-latest` runner (4 CPUs, `rustc 1.100.1`), median of 5 runs over synthetic validated `flighttape` `1.0` session pairs.

## Matched-Pair Evaluation Throughput

| Matched Pairs | Total Tapes Scored | `compare` Latency (`-o`) | Throughput |
| ---: | ---: | ---: | ---: |
| `25` | `50` | `18.15 ms` | `2,755 tapes/s` |
| `100` | `200` | `65.75 ms` | `3,042 tapes/s` |
| `250` | `500` | `160.72 ms` | `3,111 tapes/s` |
