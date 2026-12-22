# CHANGELOG

<!-- version list -->

## v1.7.2 (2026-12-22)

### Bug Fixes

- **deps**: Anyio and certifi to their CVE-fixed releases
  ([`feaab14`](https://github.com/celine-eu/flexibility-api/commit/feaab14f2aa29a22e864a94b0ec22a382bd285b9))


## v1.7.1 (2026-11-06)

### Bug Fixes

- **deps**: Celine-sdk>=2.2.3, the MQTT listener outlives a broker restart
  ([`a9f5bcb`](https://github.com/celine-eu/flexibility-api/commit/a9f5bcb66765f47b2f2564abac5534a2e85e62c4))


## v1.7.0 (2026-11-06)

### Features

- Settle fair commitment outcomes behind FAIR_SETTLEMENT_ENABLED
  ([`98ecc6c`](https://github.com/celine-eu/flexibility-api/commit/98ecc6c706e5561a2da54489cafd902bc532f8dd))


## v1.6.0 (2026-10-26)

### Bug Fixes

- **suggestions**: Refuse an accept that has no meter or community
  ([`15b9891`](https://github.com/celine-eu/flexibility-api/commit/15b989174eb66733313b5144f6920c9180a5a7c7))

### Features

- Normalize CELINE_POICIES* use
  ([`e44cfcb`](https://github.com/celine-eu/flexibility-api/commit/e44cfcb791ebbcd018e26482ebd3c9ec648e3e3a))


## v1.5.0 (2026-10-08)

### Bug Fixes

- Opportunity nudges are sent per registry community, with its own forecast and members
  ([`18a3641`](https://github.com/celine-eu/flexibility-api/commit/18a3641ee2c5ab74cfd65ef2387c181a96b38992))

- Package policies in the wheel, scope /export, configurable oidc client
  ([`487a877`](https://github.com/celine-eu/flexibility-api/commit/487a877347243b8600c9a3d31a7a5c1cb6667199))

### Chores

- Drop the celine-sdk release TODOs now that 2.0.0 ships them
  ([`23b7dd9`](https://github.com/celine-eu/flexibility-api/commit/23b7dd907a15737d2ffb356ea28bff4f8767ca53))

- Upgrade celine-sdk to 2.0.0
  ([`bac5d59`](https://github.com/celine-eu/flexibility-api/commit/bac5d59d9d9a332b4dc6a6830dd487a1bf1deb92))

- Upgrade sdk
  ([`771cff6`](https://github.com/celine-eu/flexibility-api/commit/771cff6f2fb13fd6df995c3d8c878690f1c1c450))

### Features

- Name the route template on refusals recorded by the policy middleware
  ([`62cf726`](https://github.com/celine-eu/flexibility-api/commit/62cf72621cf54eab7a0b94bbb7dfe1b8f2cdeae9))

- Record every refusal with the caller on celine.audit, serve API docs only in dev
  ([`761aa97`](https://github.com/celine-eu/flexibility-api/commit/761aa9752ec5c25ed382eed92ed5b3c3a404f6a1))


## v1.4.2 (2026-09-08)

### Bug Fixes

- Add tests, closes #21 #22, update harness
  ([`87e588a`](https://github.com/celine-eu/flexibility-api/commit/87e588aa4cf50a57ae841a7a7e934d7ce109dee4))

- Settle every open commitment closed by period end, retry daily, timer fallback; bump celine-sdk
  1.17.1; ci: build-and-inspect v3.0.1
  ([`ad74bb4`](https://github.com/celine-eu/flexibility-api/commit/ad74bb4ab1d1731eea66f0a9d667a604ca1bb129))

### Chores

- Fix tests
  ([`01b827d`](https://github.com/celine-eu/flexibility-api/commit/01b827d7eccaac687112a4fd222f7c05b65862e8))


## v1.4.1 (2026-07-22)

### Bug Fixes

- **suggestions**: Show all open windows, render community-local times, drop post-21:00 windows
  ([`53ea20c`](https://github.com/celine-eu/flexibility-api/commit/53ea20c214f4de5820a195c92276186b8b51a8c4))


## v1.4.0 (2026-07-22)

### Features

- **suggestions**: Pass window confidence through as nullable measured value
  ([`2ca9e2c`](https://github.com/celine-eu/flexibility-api/commit/2ca9e2c105438092838dbc3245a9ed67fad4a111))


## v1.3.0 (2026-07-03)

### Features

- **suggestions**: Community-driven visibility with per-device enrichment
  ([`fe16adb`](https://github.com/celine-eu/flexibility-api/commit/fe16adbb5f69111018e6b3405c2bd6aa23a7a4bc))


## v1.2.1 (2026-07-02)

### Bug Fixes

- Use groups extraction from sdk
  ([`6979000`](https://github.com/celine-eu/flexibility-api/commit/697900089cb178af96791cf02edfe908c5ee2b96))

### Chores

- Upgrade celine-sdk to 1.13.0
  ([`c9350da`](https://github.com/celine-eu/flexibility-api/commit/c9350da88882a97892c48ba567766233786e2b7a))


## v1.2.0 (2026-05-07)

### Chores

- Update docs
  ([`38ee861`](https://github.com/celine-eu/flexibility-api/commit/38ee861314fa7d46098302f46b62697ba7f67f9f))

- Update docs
  ([`bee0a02`](https://github.com/celine-eu/flexibility-api/commit/bee0a02cf22c725864a427d00cd810bf0ac32ed7))

- Upgrade celine-sdk to 1.11.0
  ([`fa3414d`](https://github.com/celine-eu/flexibility-api/commit/fa3414dd8622c0c4c7cbb331109f41297ff8a6a9))

- Upgrade celine-sdk to 1.12.0
  ([`4c33c68`](https://github.com/celine-eu/flexibility-api/commit/4c33c683d425d3a612263d91f91d418586e76269))

- Upgrade celine-sdk to 1.12.1
  ([`a18f2d4`](https://github.com/celine-eu/flexibility-api/commit/a18f2d43f92ad9ef953f6e100b13744b0074e1e9))

- **deps**: Bump fastapi from 0.135.3 to 0.136.1
  ([`1d8c044`](https://github.com/celine-eu/flexibility-api/commit/1d8c0443197bc78a6cc2f78b7fe01b0dabba6a19))

- **deps**: Bump pydantic from 2.12.5 to 2.13.3
  ([`e652a72`](https://github.com/celine-eu/flexibility-api/commit/e652a727604c33dc564ef2061c5cdb91bef99ac3))

- **deps**: Bump pydantic-settings from 2.13.1 to 2.14.0
  ([`f15382c`](https://github.com/celine-eu/flexibility-api/commit/f15382c819d4506b051f655748585598081e1fd5))

- **deps**: Update uvicorn[standard] requirement
  ([`ef84fcb`](https://github.com/celine-eu/flexibility-api/commit/ef84fcba5261c3c26c727f9fa4afa664e8868df7))

- **deps-dev**: Bump pytest
  ([`e07a636`](https://github.com/celine-eu/flexibility-api/commit/e07a636041986d6b79732bce8e1e26ec542394c2))

### Continuous Integration

- Bump the actions group across 1 directory with 3 updates
  ([`1f4da53`](https://github.com/celine-eu/flexibility-api/commit/1f4da53b5babecb81ffdf50d36b916a9036b2751))

### Features

- Schedule nudge on pipeline run
  ([`977bb00`](https://github.com/celine-eu/flexibility-api/commit/977bb00d61a0c19af6d7144fcb158c17d7212a83))


## v1.1.0 (2026-04-16)

### Chores

- Upgrade celine-sdk to 1.10.0
  ([`c1b52ee`](https://github.com/celine-eu/flexibility-api/commit/c1b52eeb673b093dfc7bb83de6e46bfeea0e44bc))

- Upgrade celine-sdk to 1.7.0
  ([`863d8ff`](https://github.com/celine-eu/flexibility-api/commit/863d8ff28096fdccda38e3fae2359e95e10f4eb4))

- Upgrade celine-sdk to 1.8.0
  ([`aa2fb2b`](https://github.com/celine-eu/flexibility-api/commit/aa2fb2bf6b155dcf44c60bc7835c15a109e1cc4d))

### Features

- Add export api
  ([`06aa431`](https://github.com/celine-eu/flexibility-api/commit/06aa4313b8065d009e3494c192825f5c95dfcf31))


## v1.0.1 (2026-04-07)

### Bug Fixes

- Correct docker build image
  ([`d752cd3`](https://github.com/celine-eu/flexibility-api/commit/d752cd33caa590b1577297e1c5a96d9a737d0ba3))

- Correct Dockerfile build
  ([`0a72797`](https://github.com/celine-eu/flexibility-api/commit/0a72797efc1c7b79a730f2584196448233a23e4b))


## v1.0.0 (2026-04-07)

- Initial Release
