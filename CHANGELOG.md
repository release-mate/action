# Changelog

## [1.3.1](https://github.com/release-mate/action/compare/v1.3.0...v1.3.1) (2027-01-02)


### Bug Fixes

* **workflow:** Stop the release job if it runs for over 60 minutes ([#51](https://github.com/release-mate/action/issues/51)) ([64e02eb](https://github.com/release-mate/action/commit/64e02eb7c56a733b233236a2fd75ed8ce4065fd5))

## [1.3.0](https://github.com/release-mate/action/compare/v1.2.0...v1.3.0) (2027-01-02)


### Features

* Add all_outputs for per-package release details ([#43](https://github.com/release-mate/action/issues/43)) ([d42e5c3](https://github.com/release-mate/action/commit/d42e5c37d0f0bd58657ac5d20a3036202e498582))


### Bug Fixes

* Correct input and output descriptions ([#41](https://github.com/release-mate/action/issues/41)) ([ac41098](https://github.com/release-mate/action/commit/ac41098b1304d3582bb599f99cfc20c8ddc11277))
* **setup:** Find newly installed tools when wiring git hooks ([#32](https://github.com/release-mate/action/issues/32)) ([b16a18f](https://github.com/release-mate/action/commit/b16a18fd7891eea082063fb199820dbb71ad395f))

## [1.2.0](https://github.com/release-mate/action/compare/v1.1.1...v1.2.0) (2026-06-05)


### Features

* **setup:** Best-effort Sigstore signature verification ([6f7d643](https://github.com/release-mate/action/commit/6f7d643e40b7ad15a9c022ffc5364595a03cd4b1))


### Bug Fixes

* **docs:** Rename GitHub Action, update release version URLs ([4230e7c](https://github.com/release-mate/action/commit/4230e7cbec7b5ed489ccfeaab443cb66c4c2b331))

## [1.1.1](https://github.com/release-mate/action/compare/v1.1.0...v1.1.1) (2026-05-12)


### Bug Fixes

* **setup:** Improve Linux installer reliability ([50f7a43](https://github.com/release-mate/action/commit/50f7a432dad29c061ac3ba02ebe335ec720e34cf))

## [1.1.0](https://github.com/release-mate/action/compare/v1.0.0...v1.1.0) (2026-05-11)


### Features

* Pass through release-please skip and monorepo inputs ([35a5427](https://github.com/release-mate/action/commit/35a542793a75aa775d2fe58cf1b4feab24dcffca))

## 1.0.0 (2026-05-07)

Initial release of the release-mate GitHub App, composite action, and reusable workflow.

### Features

* Add composite action and reusable workflow ([34f1e1d](https://github.com/release-mate/action/commit/34f1e1d654e0350d4acb0b107df8f182d1a11f41))
* Verify committed binary checksum on install ([722157c](https://github.com/release-mate/action/commit/722157c33b5c9daf75aadf532ee3ff0d9cf550a4))


### Bug Fixes

* **ci:** Apply missing gitleaks license ([54f297d](https://github.com/release-mate/action/commit/54f297d66916235a07e05e0151b2fff3cfe6ecaa))
* **ci:** Prefer using mado via the GitHub Action ([61a9b50](https://github.com/release-mate/action/commit/61a9b5041004dc9975218673e3fa2269764c74d7))
* **docs:** Ignore release-please generated changelog ([fd01c6b](https://github.com/release-mate/action/commit/fd01c6b57065b2ba33a2bed9a872deb788a5d3fa))
* Drop contents: read from reusable workflow job ([a0f36af](https://github.com/release-mate/action/commit/a0f36afed31a0b0ea82bc5ea4e482bb7040d2b79))
* Rename app-id input to client-id ([61bbe29](https://github.com/release-mate/action/commit/61bbe29241b169c5d4b12ef71d22580752dd0fee))
