# Changelog

## [1.3.0](https://github.com/homelab-selfuryon/github-workflows/compare/v1.2.1...v1.3.0) (2026-12-07)


### Features

* **app-release, app-promote:** name the artifact and the source commit in version files ([#40](https://github.com/homelab-selfuryon/github-workflows/issues/40)) ([bd8ce2f](https://github.com/homelab-selfuryon/github-workflows/commit/bd8ce2f1eedeb3f7c15eff64e12bab96e5f6ecda))

## [1.2.1](https://github.com/homelab-selfuryon/github-workflows/compare/v1.2.0...v1.2.1) (2026-12-03)


### Bug Fixes

* **app-release:** attest SLSA v1 provenance ([#36](https://github.com/homelab-selfuryon/github-workflows/issues/36)) ([a069290](https://github.com/homelab-selfuryon/github-workflows/commit/a069290c3addee7da73d03c2e2d84d732357f451))

## [1.2.0](https://github.com/homelab-selfuryon/github-workflows/compare/v1.1.2...v1.2.0) (2026-12-02)


### Features

* add render-diff workflow ([#33](https://github.com/homelab-selfuryon/github-workflows/issues/33)) ([e64658c](https://github.com/homelab-selfuryon/github-workflows/commit/e64658ccc45da478136f7fcb717b668374aac1a1))
* **app-release:** scan the image and attest scan and provenance ([#32](https://github.com/homelab-selfuryon/github-workflows/issues/32)) ([baee939](https://github.com/homelab-selfuryon/github-workflows/commit/baee9399dec98823a953e90bf564d95818349ed9))

## [1.1.2](https://github.com/homelab-selfuryon/github-workflows/compare/v1.1.1...v1.1.2) (2026-11-27)


### Bug Fixes

* **app:** point a missing gitops directory to the catalog ([#26](https://github.com/homelab-selfuryon/github-workflows/issues/26)) ([0cef5dc](https://github.com/homelab-selfuryon/github-workflows/commit/0cef5dcb3ee5a6f126e86acf1fe527a8201680a1))

## [1.1.1](https://github.com/homelab-selfuryon/github-workflows/compare/v1.1.0...v1.1.1) (2026-11-17)


### Bug Fixes

* **app-promote:** refuse a tag that is not on main ([#16](https://github.com/homelab-selfuryon/github-workflows/issues/16)) ([23ec7a3](https://github.com/homelab-selfuryon/github-workflows/commit/23ec7a35e66504632f599e658794c33fcf6371e0))

## [1.1.0](https://github.com/homelab-selfuryon/github-workflows/compare/v1.0.1...v1.1.0) (2026-11-15)


### Features

* **devenv-update:** enable auto-merge on the devenv.lock PR ([#13](https://github.com/homelab-selfuryon/github-workflows/issues/13)) ([4930c77](https://github.com/homelab-selfuryon/github-workflows/commit/4930c77cf29d8cc76f4a4cd6599b85b7d681cc1b))

## [1.0.1](https://github.com/homelab-selfuryon/github-workflows/compare/v1.0.0...v1.0.1) (2026-11-08)


### Bug Fixes

* publish and resolve org CUE modules under ghcr.io/homelab-selfuryon/cue ([#2](https://github.com/homelab-selfuryon/github-workflows/issues/2)) ([8659a11](https://github.com/homelab-selfuryon/github-workflows/commit/8659a112e1b28cd79db7d3e2e93dcc6e5fbca599))

## 1.0.0 (2026-11-08)


### Features

* initial import ([e4df6e4](https://github.com/homelab-selfuryon/github-workflows/commit/e4df6e44bdedef957e0f0ded1d6495ef7cef3312))


### Bug Fixes

* **octo-sts:** match the ID-based OIDC subject ([ee17809](https://github.com/homelab-selfuryon/github-workflows/commit/ee1780984d5ea765da7912cf7274b33d2f44f02c))
