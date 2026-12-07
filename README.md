# mini-monitor

A small Linux command-line tool that shows the most useful laptop stats in one place:

- current date and time
- battery percentage, charging status, and whether the charger is plugged in
- temperature of every thermal zone reported by the kernel

It reads the values straight from `/sys`, so it needs no daemon, no root access, and no background service. Everything is shown in a compact box that stays centered in your terminal.

This started as a learning project for Rust and is intentionally small: two dependencies, no config file, no TUI framework.

## Preview

```
╭─ r3zA0x ───────────────────────────────────────╮
│   Sen, 07 Des 2026 · 10:19:27                  │
│                                                │
├────────────────────────────────────────────────┤
│   Baterai █████░░░░░  47%  (mengisi)           │
│   Charger terpasang                            │
├────────────────────────────────────────────────┤
│   Suhu    acpitz 47.0°C                        │
╰────────────────────────────────────────────────╯
```

Colours are added when the output goes to a terminal. When you pipe the output or set `NO_COLOR=1`, the box is printed in plain text.

## Requirements

- Linux (values come from `/sys/class/...`)
- Rust 1.85 or newer (the project uses the 2024 edition)

## Build and run

```sh
# show the report once
cargo run

# refresh every 2 seconds until Ctrl+C
cargo run -- watch

# build a release binary
cargo build --release
./target/release/mini-monitor
```

If you run the binary directly, its name is `mini-monitor` (the original spec called it `mmon`, but `Cargo.toml` does not rename it).

Any argument other than `watch` prints an error and exits with code 2.

## What it reads

| Item | Source | Notes |
|------|--------|-------|
| Time | local clock via `chrono` | formatted in Indonesian, e.g. `Sen, 07 Des 2026 · 10:19:27` |
| Battery level | `/sys/class/power_supply/BAT0/charge_now` and `charge_full` | integer division, so `50/100` shows `50%` |
| Battery status | `/sys/class/power_supply/BAT0/status` | `Charging`, `Discharging`, `Full`, and `Not charging` are translated to Indonesian |
| Charger | `/sys/class/power_supply/ADP1/online` | `1` = plugged in, `0` = unplugged |
| Temperature | `/sys/class/thermal/thermal_zone*/type` and `temp` | values are milli-Celsius, shown as °C with one decimal |

Missing files never crash the program. If a value cannot be read, you get `?`, `tidak diketahui` ("unknown"), or `tidak terbaca` ("not readable") instead.

## Project layout

```
src/
  main.rs        CLI entry point: once, or `watch` loop
  lib.rs         library root, re-exports every module
  model.rs       Laporan struct and Charger enum
  laporan.rs     collects all readings into one report
  baca.rs        safe /sys file readers (return Option)
  baterai.rs     battery percentage, battery status, charger status
  suhu.rs        scans thermal zones, sorted by name
  waktu.rs       local date and time formatting
  konstanta.rs   hardcoded /sys paths
  ui/            box rendering, colours, layout, battery bar
    render.rs    builds and prints the box
    layout.rs    box width, terminal size, screen clearing
    bar.rs       battery bar and colour thresholds
    teks.rs      visible-width padding and labels
    garis.rs     box borders
    warna.rs     ANSI palette and colour enable/disable
tests/           integration tests for each module
```

The rendering code lives in `src/ui/` and does not touch sensor logic. It only receives a `Laporan` and draws it. The rest of the program works without it.

## Configuration

There is none. Three paths are hardcoded in `src/konstanta.rs`:

```rust
pub const BAT0: &str = "/sys/class/power_supply/BAT0";
pub const AC: &str = "/sys/class/power_supply/ADP1";
pub const THERMAL: &str = "/sys/class/thermal";
```

If your machine uses a different battery or AC adapter name, change those constants. You can list the available names with:

```sh
ls /sys/class/power_supply/
```

## Tests

```sh
cargo test
cargo clippy --all-targets
```

The tests use temporary directories, so they do not depend on your real hardware and they do not read `/sys` (except one smoke test that collects a report).

## Known limitations

- **Linux only.** Windows and macOS have no `/sys`.
- **Hardcoded device names.** `BAT0` and `ADP1` are common, but not universal.
- **Charge units only.** Some laptops expose `energy_now` / `energy_full` instead of `charge_now` / `charge_full`. On those machines the battery level shows `?` even though everything else works.
- **Fixed box width.** The box is 50 columns wide. It is only centered when the terminal is wider than that; narrower terminals will wrap the output.
- **Indonesian labels.** Battery status and the clock use Indonesian day/month names, matching the original spec.
- **Temperature thresholds are decorative.** Colour changes are only a visual hint; always trust the printed number.

## License

No license file is included yet. Add one before distributing or accepting contributions.
