# Secondtake Performance & Scale Benchmarks

<p align="center">
  <img src="media/benchmark-chart.svg" alt="secondtake benchmark profile" width="920">
</p>

Measured by `.github/workflows/bench.yml` (`scripts/bench.py`) from a thin-LTO symbol-stripped `--release` build (`744.4 KiB`, `762,264` bytes) on a GitHub-hosted `ubuntu-latest` runner (`AMD EPYC 7763 64-Core Processor`, 4 CPUs, `rustc 1.100.1`), median of 5 runs over synthetic validated `flighttape` `1.0` session pairs:

## Matched-Pair Evaluation Throughput

| Matched Pairs | Total Tapes Scored | `compare` Latency (`-o`) | Pair Rate | Tape Throughput |
| ---: | ---: | ---: | ---: | ---: |
| `25` | `50` | `15.36 ms` | `1,628 pairs/s` | `3,255 tapes/s` |
| `100` | `200` | `56.51 ms` | `1,770 pairs/s` | `3,539 tapes/s` |
| `250` | `500` | `138.57 ms` | `1,804 pairs/s` | `3,608 tapes/s` |
