# aurora-power

Native Apple Silicon Linux battery and SMC power-rail profiler, die-temperature-matched A/B/B/A benchmarker, and `pm_genpd_summary` cold-boot vs post-S2R power-leak detector, written in Blood (`v0.0.24`).

Works across Apple Silicon Macs running Linux (M1 / M1 Pro / M1 Max through M4 / M4 Max / M5 / M6) with zero C shims or runtime dependencies.

## Features

- **`snapshot`** — Auto-discovers Apple SMC `hwmon` sensors (`macsmc*` power rails `PSTR`, `PHPC`, `PSVR`, `PMVC`, `PDBR`, `P5SR`, `PPMC`, `PPSC`, `DRAM`, `Heatpipe`, `3.8V`, plus die/SoC temperatures while filtering powered-off GPU sensors), optional debugfs `macsmc-hwmon/keys` enrichment, `macsmc-battery` telemetry with estimated battery hours (`energy_now / |power_now|`), backlight brightness, `platform_profile`, `/sys/power/mem_sleep` + `suspend_stats`, CPU `cpufreq` policies/governors, and optional 1-second GPU IRQ/s delta from `/proc/interrupts`. Emits aligned tables or JSON (`--json`).
- **`bench`** — Samples total battery / `PSTR` watts, all SMC power rails, SoC die temperature, and battery percentage over `N` seconds; computes `min`, `p25`, `median`, `mean`, `p95`, and `max` per rail and writes structured JSON (`--out FILE.json`).
- **`compare`** — Compares two `bench` JSON captures rail-by-rail (median & min watts, `ΔW`, `Δ%`), explicitly warns when `|Δdie_temp| > --max-temp-delta` (die-temp-matching guard against thermal leakage skew), and exits non-zero if median total power regresses beyond `--regression-mw` for CI/post-deploy gates.
- **`genpd-diff`** — Parses `/sys/kernel/debug/pm_genpd/pm_genpd_summary` and `apple_pmgr_boot_census` captures to report every power-domain state change (highlighting cold-boot leaks such as `on -> off-0` or `CLKGATE -> PWRGATE`) plus domains still `on` / `ACTIVE` with zero active children or devices.

## Build & Test

Requires Blood `0.0.24` (`export PATH="$HOME/.blood/bin:$PATH"`).

```sh
blood check
blood test
blood lint
blood build --release -o aurora-power
```

Run extended property-based testing across 64 seeds (with automatic tape shrinking):

```sh
blood test --seeds 64
```

All sysfs parsers, benchmarker, comparator, `genpd-diff`, and CLI subcommands are effect-typed (`needs { std.sys.Fs, std.sys.Stdio, std.sys.Clock }`) and deterministically tested in memory using `std.sys.MemFs`, `std.sys.Clock.Fixed`, and `std.sys.Stdio.Capture`.

## Usage

```sh
# Point-in-time snapshot (table or JSON)
./aurora-power snapshot
./aurora-power snapshot --json --gpu-irq
./aurora-power snapshot --sysfs /path/to/mock-sys

# 30-second idle power benchmark saved to JSON
./aurora-power bench --seconds 30 --interval-ms 250 --label baseline --out baseline.json
./aurora-power bench --seconds 30 --interval-ms 250 --label candidate --out candidate.json

# Rail-by-rail comparison with die-temp guard & 50 mW regression gate
./aurora-power compare baseline.json candidate.json --max-temp-delta 3.0 --regression-mw 50

# Cold-boot vs post-S2R power-domain leak diff
./aurora-power genpd-diff cold-genpd.txt post-s2r-genpd.txt
./aurora-power genpd-diff fixtures/cold-genpd.txt fixtures/s2r-genpd.txt --json
```

## Layout

- `package.blood` — Package manifest (`aurora_power.main`)
- `src/types.blood` — JSON-serializable telemetry, benchmark, comparison, and genpd data types
- `src/stats.blood` — Total-order float sorting, R-7 percentiles, summary statistics, and fixed-point formatting
- `src/sysfs.blood` — Apple SMC `hwmon`, battery, backlight, `platform_profile`, sleep, `cpufreq`, and GPU IRQ readers
- `src/bench.blood` — Multi-sample benchmarker and rail-by-rail thermal-guarded comparator
- `src/genpd.blood` — `pm_genpd_summary` and `apple_pmgr_boot_census` parser and cold-boot leak diff engine
- `src/format.blood` — Aligned terminal table formatters
- `src/main.blood` — CLI parser and command dispatcher
- `src/aurora_power_tests.blood` — `MemFs` integration tests and `std.Tape` property tests
- `fixtures/` — Sample `pm_genpd_summary` and `BenchReport` fixtures for offline smoke tests

## Author

AxxzyWasTaken <axxzytte@gmail.com>
