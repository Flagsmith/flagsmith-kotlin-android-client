# Changelog

## [1.13.0](https://github.com/Flagsmith/flagsmith-kotlin-android-client/compare/v1.12.0...v1.13.0) (2026-12-17)


### Features

* sign releases with Sigstore alongside PGP ([#115](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/115)) ([182aba5](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/182aba57d6f1b9914361faa303a62a97a44e4a6b))


### CI

* Update sdk-spec to v0.10.1 ([#118](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/118)) ([e40fd2f](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/e40fd2f4d72202ec9368e5f1d6fdef3a7f11e2e3))


### Dependency Updates

* Pin Flagsmith/sdk-spec action to 942568f ([#117](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/117)) ([dbae628](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/dbae628c8a0e03bfcc88c3ab20411e589c8e2d0f))
* Update GitHub Actions (major) ([#114](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/114)) ([b5bea42](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/b5bea42ae3a2bd43dd41ffa2bcce5f037eea467b))
* Update Gradle to v8.14.9 [SECURITY] ([#120](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/120)) ([29105e9](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/29105e9364d201df0846a4c639613d36e7e681be))


### Other

* harden release and CI workflows ([#108](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/108)) ([ec7f143](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/ec7f1430be9111d1c8d5ad296d6a4f7997d93527))
* remove release-please workflow ([#109](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/109)) ([51b62df](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/51b62df6fafa573e5b24edd567e340accc9b08b1))
* Use the shared Renovate preset ([#116](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/116)) ([e9a6b23](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/e9a6b239415a0c0b75532303983361b8025030bc))
* Verify build toolchain downloads against pinned checksums ([#121](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/121)) ([0d99479](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/0d994792895601402038ca7ccce6253131f7688f))

## [1.12.0](https://github.com/Flagsmith/flagsmith-kotlin-android-client/compare/v1.11.0...v1.12.0) (2026-11-23)


### Features

* Every SDK includes `reason` in responses for identity and environment flags ([#106](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/106)) ([c786bff](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/c786bff37a9c566917603f8c6aa50577321d0023))

## [1.11.0](https://github.com/Flagsmith/flagsmith-kotlin-android-client/compare/v1.10.0...v1.11.0) (2026-11-13)


### Features

* Retry event delivery and flush on close ([#102](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/102)) ([7fdc86d](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/7fdc86db68d62f1ef587547557672e31d5846454))


### Other

* Enable Renovate dependency dashboard ([#101](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/101)) ([40a835d](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/40a835d01452c39c2d7b3ea9739c941797c0005f))

## [1.10.0](https://github.com/Flagsmith/flagsmith-kotlin-android-client/compare/v1.9.0...v1.10.0) (2026-11-10)


### Features

* Support `getExperimentFlag`, `trackEvent` and `trackExposure` methods ([#98](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/98)) ([6989568](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/6989568a390dc5049930cf4164f4cd1ec821e459))


### Bug Fixes

* Send the Flagsmith-SDK-User-Agent header so Flagsmith can tell which SDK sent each request ([#99](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/99)) ([0c50799](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/0c50799cfff08c1d7d834332d6a6f9c4e0ae3168))
* Send trait values with their JSON types ([#90](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/90)) ([644d69f](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/644d69f792a0904b8333cbc4b0b85d7a377620e1))


### CI

* Run the Flagsmith SDK behavioural spec ([#89](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/89)) ([169807e](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/169807e6e9bc7d4f08f097f8827f197b26640e93))


### Other

* Give Renovate's pull requests Conventional Commit titles ([#94](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/94)) ([1e5a09e](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/1e5a09e911a0554249bf53536013cec8cad9ddc7))
* Let Renovate keep updating spec bumps the webhook handler commits to ([#95](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/95)) ([07f9181](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/07f9181afe262b7f95d32f916ff6a459b53555f3))

## [1.9.0](https://github.com/Flagsmith/flagsmith-kotlin-android-client/compare/v1.8.0...v1.9.0) (2026-04-15)


### Features

* Send a standard User-Agent: sdk-name/version header ([#83](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/83)) ([5956f8d](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/5956f8d36661f075852f0e505abbf0567b9a347f))


### Other

* Add `CODEOWNERS` ([#72](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/72)) ([a9ecc05](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/a9ecc055d89ba42d943fbe88e10e1d18ba03f33a))
* Remove amannn/action-semantic-pull-request workflow ([#80](https://github.com/Flagsmith/flagsmith-kotlin-android-client/issues/80)) ([3076d21](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/3076d21f16beccfa5742d29609df3301dba3f917))

## [1.8.0](https://github.com/Flagsmith/flagsmith-kotlin-android-client/compare/v1.7.4...v1.8.0) (2025-07-08)


### Features

* Make most Feature fields optional ([dcb4afb](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/dcb4afb8cc4152aae3f292c9d020a28c92458269))

## [1.7.4](https://github.com/Flagsmith/flagsmith-kotlin-android-client/compare/v1.7.3...v1.7.4) (2025-07-04)


### Bug Fixes

* Exclude transient query parameter from identities request when false ([0a0fc35](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/0a0fc35253975ecc17a3730501e1d832db98fb75))


### CI

* add release please ([4b49100](https://github.com/Flagsmith/flagsmith-kotlin-android-client/commit/4b49100745822341ea68dea2a6f21b3ff7bf4598))

<!-- Generated by https://github.com/rhysd/changelog-from-release v3.9.0 -->
