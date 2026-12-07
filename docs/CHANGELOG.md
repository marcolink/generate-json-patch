## [1.2.12](https://github.com/marcolink/generate-json-patch/compare/v1.2.11...v1.2.12) (2026-12-07)

### Bug Fixes

* preserve array changes at maxDepth ([#25](https://github.com/marcolink/generate-json-patch/issues/25)) ([f9b5b2b](https://github.com/marcolink/generate-json-patch/commit/f9b5b2b8a06f4e8af0875b318c7693b5a8d9f73b)), closes [#24](https://github.com/marcolink/generate-json-patch/issues/24)

## [1.2.11](https://github.com/marcolink/generate-json-patch/compare/v1.2.10...v1.2.11) (2026-12-07)

## [1.2.10](https://github.com/marcolink/generate-json-patch/compare/v1.2.9...v1.2.10) (2026-11-24)


### Performance Improvements

* speed up array move detection ([#26](https://github.com/marcolink/generate-json-patch/issues/26)) ([2fd4851](https://github.com/marcolink/generate-json-patch/commit/2fd4851c0cec93b523114f56320693e1e723a1f0))

## [1.2.9](https://github.com/marcolink/generate-json-patch/compare/v1.2.8...v1.2.9) (2026-02-13)


### Bug Fixes

* release with dist folder ([d99e792](https://github.com/marcolink/generate-json-patch/commit/d99e7929cbcda0b332904cedb2953c89cb50617c))

## [1.2.8](https://github.com/marcolink/generate-json-patch/compare/v1.2.7...v1.2.8) (2026-02-12)


### Bug Fixes

* update npm trusted publishing release config ([a6197dd](https://github.com/marcolink/generate-json-patch/commit/a6197ddf3dac1435d82e9884990c9dd3ef44a22f))

## [1.2.7](https://github.com/marcolink/generate-json-patch/compare/v1.2.6...v1.2.7) (2026-02-12)


### Bug Fixes

* **ci:** remove setup-node registry auth for npm trusted publishing ([32d468d](https://github.com/marcolink/generate-json-patch/commit/32d468d664704afa5fea50327b31860b4098b45c))

## [1.2.6](https://github.com/marcolink/generate-json-patch/compare/v1.2.5...v1.2.6) (2026-02-12)


### Bug Fixes

* escape JSON pointer tokens in generated paths ([#22](https://github.com/marcolink/generate-json-patch/issues/22)) ([ff12c21](https://github.com/marcolink/generate-json-patch/commit/ff12c212a720778cf93aa72f8076247a7864975e))

## [1.2.5](https://github.com/marcolink/generate-json-patch/compare/v1.2.4...v1.2.5) (2025-10-28)


### Bug Fixes

* object with hasOwnProperty key ([#15](https://github.com/marcolink/generate-json-patch/issues/15)) ([93ad8e2](https://github.com/marcolink/generate-json-patch/commit/93ad8e2dfca4c0977e3e310c10c6b3ee997c5415))

## [1.2.4](https://github.com/marcolink/generate-json-patch/compare/v1.2.3...v1.2.4) (2024-09-04)


### Bug Fixes

* ignore key order when comparing objects at max depth ([0c59d87](https://github.com/marcolink/generate-json-patch/commit/0c59d87e358c48d804ec4a5a7e059481bbe64c13))

## [1.2.3](https://github.com/marcolink/generate-json-patch/compare/v1.2.2...v1.2.3) (2024-09-04)


### Bug Fixes

* **maxDepth:** do not return a replace operation for identical array hashes ([128034e](https://github.com/marcolink/generate-json-patch/commit/128034ed26253830a26e385817a66151f522d641))

## [1.2.2](https://github.com/marcolink/generate-json-patch/compare/v1.2.1...v1.2.2) (2024-09-03)


### Bug Fixes

* respect maxDepth for array values ([623fc53](https://github.com/marcolink/generate-json-patch/commit/623fc53dfb9392381451febd20897bb25363130a))

## [1.2.1](https://github.com/marcolink/generate-json-patch/compare/v1.2.0...v1.2.1) (2024-09-03)


### Bug Fixes

* maxDepth was not respected fully ([196c157](https://github.com/marcolink/generate-json-patch/commit/196c157a302d4318a4ec63a010eb7fc946dd0032))

# [1.2.0](https://github.com/marcolink/generate-json-patch/compare/v1.1.1...v1.2.0) (2024-09-03)


### Bug Fixes

* linting ([6c689b5](https://github.com/marcolink/generate-json-patch/commit/6c689b579713c5f99ed858fe4f71ca8dca987693))


### Features

* add max depth config ([6ea96bc](https://github.com/marcolink/generate-json-patch/commit/6ea96bcc33e42242bacc127f87ef85051bece0b0))

## [1.1.1](https://github.com/marcolink/generate-json-patch/compare/v1.1.0...v1.1.1) (2024-05-22)


### Bug Fixes

* loose json value type ([ead7084](https://github.com/marcolink/generate-json-patch/commit/ead7084670d2c1191000f4c9dd181c7fe5351bef))

# [1.1.0](https://github.com/marcolink/generate-json-patch/compare/v1.0.1...v1.1.0) (2023-09-25)


### Features

* use LCS to find the least required move operations ([c0a1c83](https://github.com/marcolink/generate-json-patch/commit/c0a1c83159c2e2eda9b6cfa271b84b3223ff2b05))

## [1.0.1](https://github.com/marcolink/generate-json-patch/compare/v1.0.0...v1.0.1) (2023-09-09)


### Bug Fixes

* add changelog ([72e0ee4](https://github.com/marcolink/generate-json-patch/commit/72e0ee4b3404a57427916ea02098aa100a86f876))
