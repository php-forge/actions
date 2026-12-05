# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v3.0.5 Under development

## v3.0.4 December 5, 2026

- feat(workflows)!: add `assets.yml` and `playwright.yml`, move lint defaults to bundled files, and remove tool version inputs from `quality.yml`.

## v3.0.3 December 5, 2026

- ci(workflows): update PHP version descriptions and defaults to include `8.6`.
- feat(workflows): add `ignore-platform-reqs-php-version` input to add `--ignore-platform-reqs` only for the listed PHP versions.

## v3.0.2 November 12, 2026

- feat(testo): add junit-file input for JUnit report and update additional args handling.
- ci(actions): add the reusable `scorecard.yml` workflow to run OpenSSF Scorecard in git file mode with SARIF upload and result publishing.

## v3.0.1 October 26, 2026

- ci(actions): add the reusable `testo.yml` workflow and the `testo` composite action to run Testo suites with coverage and Codecov uploads.

## v3.0.0 August 22, 2026

- ci!: replace `super-linter.yml` with the new reusable quality and security workflows (`quality.yml`, `security.yml`, `check-security.yml`). Consumers of `super-linter.yml` must migrate to `quality.yml` (or use the provided `linter.yml` caller).
- fix(readme): update logo link and alignment in `README.md`.

## v2.0.5 September 29, 2025

- Bug #68: Add `ignore-platform-reqs` input to multiple workflow files (@terabytesoftw)

## v2.0.4 September 29, 2025

- Bug #66: Fix `linter.yml` workflow to add permissions for checks, contents, and statuses (@terabytesoftw)
- Bug #67: Enhance composer command inputs with flags and options (@terabytesoftw)

## v2.0.3 September 28, 2025

- Enh #65: Add action permission monitoring to multiple workflows (@terabytesoftw)

## v2.0.2 September 25, 2025

- Bug #64: Add validation input options for `super-linter.yml` actions (@terabytesoftw)

## v2.0.1 September 25, 2025

- Bug #62: Improve command building in `phpunit` and `infection` action for better readability and maintainability (@terabytesoftw)
- Bug #63: Change `AUTH_TOKEN` requirement to `false` in multiple workflow files (@terabytesoftw)

## v2.0.0 September 13, 2025

- Initial release for v2
- Enh #55: Add Super Linter reusable workflow for code quality checks (@terabytesoftw)
- Bug #56: Add `linter.yml` workflow configuration for pull requests and pushes (@terabytesoftw)
- Bug #57: Better naming workflow `linter.yml` to `reusable-linter.yml` (@terabytesoftw)
- Bug #58: Better naming workflow `reusable-linter.yml` to `super-linter.yml` (@terabytesoftw)
- Bug #59: Add permissions to `linter` job in `linter.yml` and `super-linter.yml` (@terabytesoftw)
- Bug #60: Update `OS` description to specify `JSON` array format for runner inputs (@terabytesoftw)
- Bug #61: Update `README.md` to include supported databases with Docker images and health check commands (@terabytesoftw)

## v2 September 25, 2025

- Initial release from `v2.0.0`
- Update last changes from `v2.0.1`
- Update last changes from `v2.0.2`

## v1.0.4 August 30, 2025

- Bug #54: Update coverage upload condition to check for coverage driver (@terabytesoftw)

## v1.0.3 August 30, 2025

- Bug #53: Update default operating systems to use `windows-2022` across workflows and documentation (@terabytesoftw)

## v1.0.2 August 27, 2025

- Bug #52: Upgrade Codecov action from `v4` to `v5` for improved functionality (@terabytesoftw)

## v1.0.1 August 17, 2025

- Bug #51: Update default `command-coverage-options` to remove specific coverage filter `--only-coverage` (@terabytesoftw)

## v1 August 17, 2025

- Initial release
