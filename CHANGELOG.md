# [2.0.0](https://github.com/contentful/integration-frontend-toolkit/compare/v1.7.5...v2.0.0) (2026-12-16)


### Bug Fixes

* require Node 26.13.0+ to match repository's nvmrc and CI ([d7ebaec](https://github.com/contentful/integration-frontend-toolkit/commit/d7ebaecfe06fc6bd75ae240318214fd783002c0e))
* require Node 26.13.0+ to match repository's nvmrc and CI ([928724d](https://github.com/contentful/integration-frontend-toolkit/commit/928724d5ae9caae739660cf02ece3e0e065b4341))


### BREAKING CHANGES

* dropped support for Node versions below 26.13.0.
Consumers installing this package on an older Node version will now
get an npm engine warning/error.

Co-Authored-By: Claude Sonnet 5 <noreply@anthropic.com>
* dropped support for Node versions below 26.13.0.
Consumers installing this package on an older Node version will now
get an npm engine warning/error.

Co-Authored-By: Claude Sonnet 5 <noreply@anthropic.com>

## [1.7.5](https://github.com/contentful/integration-frontend-toolkit/compare/v1.7.4...v1.7.5) (2026-09-16)


### Bug Fixes

* **ci:** use release automation identity for semantic-release pushes ([#146](https://github.com/contentful/integration-frontend-toolkit/issues/146)) ([1e397a0](https://github.com/contentful/integration-frontend-toolkit/commit/1e397a0f5a8ba756f407564609ac0955d58afdc2))
* **deps:** bump @contentful/f36-components and f36-tokens to v6 [AIS-432] ([1613fc8](https://github.com/contentful/integration-frontend-toolkit/commit/1613fc8631f315187f75b1cc5719ec647381384f))
* **deps:** finish Storybook v10 migration, revert other broken batch bumps [AIS-432] ([0a513bf](https://github.com/contentful/integration-frontend-toolkit/commit/0a513bf717c4d2fec0c915d02f5166c62da1cb2f)), closes [#119](https://github.com/contentful/integration-frontend-toolkit/issues/119)
* **deps:** update dependency @contentful/f36-components to v6 ([#122](https://github.com/contentful/integration-frontend-toolkit/issues/122)) ([4a2ba97](https://github.com/contentful/integration-frontend-toolkit/commit/4a2ba97482b6cc6159988a34875307186706ede4))
* **deps:** update dependency @contentful/f36-tokens to v6 ([#123](https://github.com/contentful/integration-frontend-toolkit/issues/123)) ([bba0c5b](https://github.com/contentful/integration-frontend-toolkit/commit/bba0c5b2a6a7d06923a4cfb264b81faa7ccf6323))
* **deps:** update dependency @sentry/react to v10 ([#124](https://github.com/contentful/integration-frontend-toolkit/issues/124)) ([cf6efae](https://github.com/contentful/integration-frontend-toolkit/commit/cf6efaec4e23fea919cf21a74cee5d655c5a0b80))
* **deps:** update dependency usehooks-ts to v3 ([#125](https://github.com/contentful/integration-frontend-toolkit/issues/125)) ([c840840](https://github.com/contentful/integration-frontend-toolkit/commit/c840840dabc29fc2af9bb1ffd0185dd4ee47b280))

## [1.7.4](https://github.com/contentful/integration-frontend-toolkit/compare/v1.7.3...v1.7.4) (2026-07-20)


### Bug Fixes

* migrate CODEOWNERS org handles to group-applied-ai-solutions [AIS-66] ([fd63853](https://github.com/contentful/integration-frontend-toolkit/commit/fd638530baa6625879bea5449ad1035442222327))

## [1.7.3](https://github.com/contentful/integration-frontend-toolkit/compare/v1.7.2...v1.7.3) (2026-06-29)


### Bug Fixes

* **ci:** add NODE_AUTH_TOKEN to Chromatic npm install step ([e9f706f](https://github.com/contentful/integration-frontend-toolkit/commit/e9f706f35e626b11df1a57abd4420d839e528563))
* **ci:** fetch full git history for Chromatic baseline comparison ([ea27d4a](https://github.com/contentful/integration-frontend-toolkit/commit/ea27d4a77fd384980fe18e4f16ed2862bb51fe8a))
* **security:** patch form-data CVE-2025-7783 (CVSS 9.4) ([234f03f](https://github.com/contentful/integration-frontend-toolkit/commit/234f03f9c063141d59fd4e87e1fd70ac88c87922))


### Reverts

* restore chromatic.yml to original state ([01d55e6](https://github.com/contentful/integration-frontend-toolkit/commit/01d55e6ae503bb2cec83c623a643bc1fc057f407))

## [1.7.2](https://github.com/contentful/integration-frontend-toolkit/compare/v1.7.1...v1.7.2) (2026-01-07)


### Bug Fixes

* **chromatic:** Add GitHub Packages authentication for npm install ([1c57e7f](https://github.com/contentful/integration-frontend-toolkit/commit/1c57e7f964eaa56ec3e5a0df8168614e12f268fa))
* **chromatic:** Add permissions block to workflow to resolve security alert ([1ad9ebc](https://github.com/contentful/integration-frontend-toolkit/commit/1ad9ebcaa791473d9771a5408760f9a145f577cb))

## [1.7.1](https://github.com/contentful/integration-frontend-toolkit/compare/v1.7.0...v1.7.1) (2024-05-13)


### Bug Fixes

* add semantic release bot to flow ([#73](https://github.com/contentful/integration-frontend-toolkit/issues/73)) ([191ca5a](https://github.com/contentful/integration-frontend-toolkit/commit/191ca5a67f4fbb78ef05dedf4d2b58a0d3ee12e8))

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Changelog
