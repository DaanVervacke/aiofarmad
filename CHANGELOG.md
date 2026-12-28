# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Before 1.0, breaking changes ship as minor bumps.

## [0.6.8] - 2026-12-28

### Bug Fixes

- Run each gate job on its own Python version (#27)

### Maintenance

- Bump types-pyyaml (#15)
- Bump ruff (#13)
- Bump astral-sh/setup-uv (#12)
- Bump the actions group with 2 updates (#16)
- Bump types-pyyaml (#18)
- Bump the dev-dependencies group across 1 directory with 3 updates (#19)
- Bump types-pyyaml (#22)
- Bump astral-sh/setup-uv (#20)
- Fix the audit and docs build failures (#26)
- Bump types-pyyaml (#25)
- Bump the dev-dependencies group with 3 updates (#24)
- Bump the actions group with 2 updates (#23)

## [0.6.7] - 2026-11-13

### Bug Fixes

- Raise FarmadPriceLookupError when a price lookup fails (#11)

## [0.6.6] - 2026-11-13

### Bug Fixes

- Fill missing unit prices from the pharmacy catalog when submitting an order (#10)

### Maintenance

- Bump the actions group with 3 updates (#5)
- Refresh lockfile to fix the soupsieve advisory (#7)
- Set the asyncio default fixture loop scope (#9)
- Bump the dev-dependencies group with 3 updates (#6)

## [0.6.5] - 2026-10-26

### Maintenance

- Refresh lockfile to fix aiohttp and certifi advisories
- Bump the actions group across 1 directory with 4 updates (#4)

## [0.6.4] - 2026-10-20

### Bug Fixes

- Raise FarmadRejectedError when the API refuses a request

### Maintenance

- Raise the aiohttp floor to the patched 3.14.4

## [0.6.3] - 2026-10-10

### Documentation

- Add the documentation url to the project urls

## [0.6.2] - 2026-10-10

### Maintenance

- Allow uv 0.13

## [0.6.1] - 2026-10-10

### Bug Fixes

- Raise FarmadTimeoutError when a token request times out

### Documentation

- Fix guide, contributor, and Bruno drift
- Fix PR template, changelog steps, and redaction docstring

## [0.6.0] - 2026-10-09

### Breaking Changes

- Drop the unused PharmacyLinkResult model

### Bug Fixes

- Reject non-object answers from single-object endpoints
- Map an undecodable or failing login page to library errors
- Keep not-found-is-none after a token refresh retry
- Report a pending pharmacy link and accept an explicit account id
- Send the app user agent on token requests

### Documentation

- Complete the readme against the current client
- Correct the guides and add reading and error pages
- Fix template, contributor, and changelog drift

### Features

- Raise a dedicated error for a missing account or patient id
- Pass a redirect url when submitting an online-paid order

### Maintenance

- Bump release-drafter/release-drafter (#2)

## [0.5.0] - 2026-10-02

### Features

- Port the remaining customer endpoints and pin the bundle ledger

## [0.4.0] - 2026-10-02

### Features

- Search products at one pharmacy with a search term

## [0.3.0] - 2026-10-02

### Features

- Complete multi-factor logins with a one-time code provider

## [0.2.0] - 2026-10-02

### Features

- Resolve a CNK or GTIN to the product at one pharmacy

## [0.1.0] - 2026-10-02

### Bug Fixes

- Map bad token bodies, ship the wheel license, drop dead code
- Repair the pinned upload-artifact revision in the release workflow

### Documentation

- Describe the eHealth browser session gate

### Features

- Create the aiofarmad library
- Add prescription reads through the eHealth consent session
- Model the real submitted order from a live capture

### Maintenance

- Complete the uv toolchain migration
- Strip the workflow version comments
- Migrate the release drafter config and label workflows
- Manage the changelog with git-cliff

[0.6.8]: https://github.com/DaanVervacke/aiofarmad/compare/v0.6.7...v0.6.8
[0.6.7]: https://github.com/DaanVervacke/aiofarmad/compare/v0.6.6...v0.6.7
[0.6.6]: https://github.com/DaanVervacke/aiofarmad/compare/v0.6.5...v0.6.6
[0.6.5]: https://github.com/DaanVervacke/aiofarmad/compare/v0.6.4...v0.6.5
[0.6.4]: https://github.com/DaanVervacke/aiofarmad/compare/v0.6.3...v0.6.4
[0.6.3]: https://github.com/DaanVervacke/aiofarmad/compare/v0.6.2...v0.6.3
[0.6.2]: https://github.com/DaanVervacke/aiofarmad/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/DaanVervacke/aiofarmad/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/DaanVervacke/aiofarmad/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/DaanVervacke/aiofarmad/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/DaanVervacke/aiofarmad/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/DaanVervacke/aiofarmad/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/DaanVervacke/aiofarmad/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/DaanVervacke/aiofarmad/releases/tag/v0.1.0
