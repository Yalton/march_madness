# March Madness

March Madness bracket generator — Rust (with a C++ build via `bracket_maker.cpp`).

## What's inside

- `src/main.rs` — Rust bracket generator (validates a 64-char bracket: 32 first-round games, 16 advancing, 8, 4, 2, 1 winner; the winner must already appear among the seeds)
- `bracket_maker.cpp` — C++ equivalent (`bracket_maker` binary built from it)
- `src/winning_bracket.txt` — a known-valid bracket
- `Cargo.toml`, `Cargo.lock` — Rust project

## Status

Private experiment.
