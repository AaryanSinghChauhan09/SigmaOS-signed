# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `b37d212`)
- Add SECURITY.md (2026-12-02, `aa91d10`)
- Add docs directory (2026-12-02, `6fc4851`)
- Add CHANGELOG.md (2026-12-02, `0ebf763`)
- Add Wiki documentation link to README (2026-11-24, `d258bbd`)
- Add AGENTS.md and COMPONENT.tomL (2026-11-23, `6ab04a9`)

### Fixed

- normalize SigmaOS identity in src/ (2026-11-27, `dbf7051`)

### Changed

- standardize to GPL-3.0-or-later (2026-11-30, `9d4061c`)
- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `5c37361`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `17754e3`)
- SigmaOS fork branding (2026-11-23, `c4283d2`)
- Install the Muse launcher without a checksum pin (#23) (2026-11-22, `5955b5f`)
- Update translations (#21) (2026-11-13, `9ee3e2e`)
- Update translations (#19) (2026-11-12, `be6940a`)
- Count a blank translation as missing in the catalog checks (2026-11-12, `e07156a`)
- Stop the land job when git fails mid-check (2026-11-12, `a190ea7`)
- Judge the landed patch by what it staged, not by its headers (2026-11-12, `4207642`)
- Land only edits to existing catalogs, and require every catalog (2026-11-12, `52b9fd5`)
- Translate the two notices this adds (2026-11-12, `e4419db`)
- Fail the tests when ctest finds none (2026-11-12, `422486e`)
- Unregister the translator only while there is an application (2026-11-12, `feaee73`)
- Let CI's token only read the repository (2026-11-12, `97a4d01`)
