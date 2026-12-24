# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Update upstream sergelogvinov/proxmox-cloud-controller-manager chart to v0.16.2.

- Update carvel-dev/vendir to v0.47.0 (giantswarm/cloud-provider-proxmox-app#142)
- Update architect to v10.17.5 (giantswarm/cloud-provider-proxmox-app#141)
- Update architect to v10.19.0 (giantswarm/cloud-provider-proxmox-app#147)

## [0.5.0] - 2026-11-09

### Changed

- Create the vendir update issue as the `giantswarm-project-automation` GitHub App instead of architectbot's `ISSUE_AUTOMATION` token, and take the board item when the board's auto-add adds it first (giantswarm/giantswarm#38800).
- Use the `giantswarm-release` GitHub App instead of the taylorbot personal access token to push sync commits.
- Update upstream sergelogvinov/proxmox-cloud-controller-manager chart to v0.16.1.
- Update architect to v10.14.10 (giantswarm/cloud-provider-proxmox-app#114)
- Update architect to v10.14.18 (giantswarm/cloud-provider-proxmox-app#119)
- Update architect to v10.15.1 (giantswarm/cloud-provider-proxmox-app#120)
- Update architect to v10.16.3 (giantswarm/cloud-provider-proxmox-app#121)
- Update architect to v10.16.6 (giantswarm/cloud-provider-proxmox-app#125)
- Update architect to v10.16.7 (giantswarm/cloud-provider-proxmox-app#126)
- Update architect to v10.17.2 (giantswarm/cloud-provider-proxmox-app#130)
- Update architect to v10.17.4 (giantswarm/cloud-provider-proxmox-app#133)
- Update mikefarah/yq to v4.54.3 (giantswarm/cloud-provider-proxmox-app#131)

### Added

- Run the sync script automatically on Renovate vendir branches and push the result for review.
- Add a check which fails a pull request if the sync script was not run.
- Add shared helpers file to sync dir.
- Add Github action to create an issue in `giantswarm/giantswarm` for Team Rocket on vendir updates.
- Update architect to v10.13.1 (giantswarm/cloud-provider-proxmox-app#90)
- Update architect to v10.13.2 (giantswarm/cloud-provider-proxmox-app#98)
- Update architect to v10.13.5 (giantswarm/cloud-provider-proxmox-app#100)
- Use Linux tools to manipulate chart label instead of an inscrutable Perl command.
- Update architect to v10.14.7 (giantswarm/cloud-provider-proxmox-app#104)
- Update carvel-dev/vendir to v0.46.3 (giantswarm/cloud-provider-proxmox-app#112)

### Fixed

- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.
- Use upstream version string as image tag.
- fix: rework Chart.yaml handling to ensure version numbers are updated correctly
- Disable Helm image reference verification in CI config.
- Revert 'Disable Helm image reference verification in CI config'.
- Stop overriding appVersion in chart metadata.
- Fix the sync/sync.sh script issues caused by #87.

## [0.4.2] - 2026-06-15

### Changed

- Update Proxmox app icon to `https://s.giantswarm.io/app-icons/proxmox/2/light.svg`.

## [0.4.1] - 2026-03-17

### Fixed

- Update CiliumNetworkPolicy to allow egress to world.

## [0.4.0] - 2026-03-17

### Added

- Add CiliumNetworkPolicy.

## [0.3.0] - 2026-03-05

### Changed

- Update to upstream version `0.13.0`.

## [0.2.1] - 2025-02-25

### Fixed

- Allow existingConfigSecret to accept string or null values.

## [0.2.0] - 2025-02-25

### Changed

- Push to default catalogs.

## [0.1.0] - 2025-02-21

### Added

- Initial release tracking upstream version `0.7.0`.

[Unreleased]: https://github.com/giantswarm/cloud-provider-proxmox-app/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/giantswarm/cloud-provider-proxmox-app/compare/v0.4.2...v0.5.0
[0.4.2]: https://github.com/giantswarm/cloud-provider-proxmox-app/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/giantswarm/cloud-provider-proxmox-app/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/giantswarm/cloud-provider-proxmox-app/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/giantswarm/cloud-provider-proxmox-app/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/giantswarm/cloud-provider-proxmox-app/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/giantswarm/cloud-provider-proxmox-app/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/giantswarm/cloud-provider-proxmox-app/releases/tag/v0.1.0
