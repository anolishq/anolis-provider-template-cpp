# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- A provider of simulated heaters on the C++ provider SDK 0.9.0, passing the
  conformance harness at level 2 on x86_64 and arm64 with no skips, capability
  `will` in its observe regime included.
- A release workflow publishing what `install.sh` and the Workbench read, plus
  the tagged source for the ADPP compatibility matrix.
- `scripts/rename.sh`, which renames the provider after "Use this template".

### Fixed

- `--config-schema` writes `provider_version`, which the workbench needs to
  import the provider's schema (anolishq/anolis-protocol#119).
- `just test` found no harness: `scripts/conformance.py` ran the relative
  harness path the recipe passes from a temporary directory (#7).
