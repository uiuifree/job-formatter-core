# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.0] - 2026-12-16

### Changed

- **Breaking:** The minimum supported Rust version is now 1.89 (was 1.88), because calamine 0.39
  and later require it. The API is unchanged; projects built with Rust 1.88 need to update their
  toolchain.

### Security

- The `excel` feature now depends on calamine 0.40 (was 0.38), which fixes RUSTSEC-2026-0628
  (panics and unbounded allocation on crafted `.xls` / `.xlsb` / `.ods` files). This crate only
  reads `.xlsx`, but depending on the old version made `cargo audit` fail for dependents.

## [0.2.0] - 2026-11-26

### Changed

- **Breaking:** `Headers::new` keeps repeated header names apart. The second and later columns
  with the same name are named `name#2`, `name#3`, … (a number already used by another header is
  skipped). Before, only the first column could be read and `raw_payload` dropped the rest.
  Reading by the original name with `require`, `optional`, `list` or `ensure_columns` still
  returns the first column. What changes: `columns()` returns the repeats as `name#2`, … instead
  of `name` again, and `raw_payload` holds every column under those names.

### Added

- `Row::all(name)` returns the values of every column whose original header is `name`, in order,
  trimmed, with empty values left out. A header that was literally `name#2` in the source is not
  counted as a repeat of `name`.
