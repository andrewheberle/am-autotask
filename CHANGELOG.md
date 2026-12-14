# Changelog

## [0.16.2](https://github.com/andrewheberle/am-autotask/compare/v0.16.1...v0.16.2) (2026-12-14)


### Bug Fixes

* **deps:** update cgr.dev/chainguard/static:latest docker digest to 218b3cb ([#101](https://github.com/andrewheberle/am-autotask/issues/101)) ([f88aaac](https://github.com/andrewheberle/am-autotask/commit/f88aaacd269c43241b3a12c373fc630cfc790527))
* **deps:** update cgr.dev/chainguard/static:latest docker digest to 9616212 ([#107](https://github.com/andrewheberle/am-autotask/issues/107)) ([5df447f](https://github.com/andrewheberle/am-autotask/commit/5df447f86abbb5a511c7e889f2440a0af09c8863))
* **deps:** update go toolchain directive to v1.27.5 ([#104](https://github.com/andrewheberle/am-autotask/issues/104)) ([fb74820](https://github.com/andrewheberle/am-autotask/commit/fb748202628b6d24e90e85e2b083376c9a1fb8ff))

## [0.16.1](https://github.com/andrewheberle/am-autotask/compare/v0.16.0...v0.16.1) (2026-11-30)


### Bug Fixes

* **deps:** update cgr.dev/chainguard/static:latest docker digest to 599c3cd ([#97](https://github.com/andrewheberle/am-autotask/issues/97)) ([f4806bf](https://github.com/andrewheberle/am-autotask/commit/f4806bf224285566802c9431dc0be03b8a5dfc2c))
* **deps:** update module github.com/prometheus/alertmanager to v0.35.0 ([#79](https://github.com/andrewheberle/am-autotask/issues/79)) ([0c6e829](https://github.com/andrewheberle/am-autotask/commit/0c6e8296e45b01744270613f533496e7116bb555))
* **deps:** update module github.com/prometheus/alertmanager to v0.35.1 ([#96](https://github.com/andrewheberle/am-autotask/issues/96)) ([ebe9317](https://github.com/andrewheberle/am-autotask/commit/ebe9317c1a14681bba1c3dbb987bfc49830e184d))

## [0.16.0](https://github.com/andrewheberle/am-autotask/compare/v0.15.0...v0.16.0) (2026-11-24)


### Features

* **templates:** preview alert groups from Alertmanager's API ([#92](https://github.com/andrewheberle/am-autotask/issues/92)) ([466081d](https://github.com/andrewheberle/am-autotask/commit/466081d01bc2aecce920e2b2efb622c418d60cee))


### Bug Fixes

* **deps:** update cgr.dev/chainguard/static:latest docker digest to 8658e9e ([#89](https://github.com/andrewheberle/am-autotask/issues/89)) ([4f3c3b6](https://github.com/andrewheberle/am-autotask/commit/4f3c3b63fc36d8f0f90b3d346ccf84d51b3f24c5))

## [0.15.0](https://github.com/andrewheberle/am-autotask/compare/v0.14.1...v0.15.0) (2026-11-19)


### Features

* **metrics:** add trace exemplars to Autotask request duration ([#85](https://github.com/andrewheberle/am-autotask/issues/85)) ([809be43](https://github.com/andrewheberle/am-autotask/commit/809be431a4ecd23ae1059e561d46b335bd42ab71))


### Bug Fixes

* **deps:** update go toolchain directive to v1.27.4 ([#80](https://github.com/andrewheberle/am-autotask/issues/80)) ([3f22dad](https://github.com/andrewheberle/am-autotask/commit/3f22dad77dec5032526af51201926f6f2d19367e))
* **deps:** update module github.com/andrewheberle/configger to v0.2.3 ([#82](https://github.com/andrewheberle/am-autotask/issues/82)) ([438d631](https://github.com/andrewheberle/am-autotask/commit/438d631ee09ed671450ffb81078858d41997851f))

## [0.14.1](https://github.com/andrewheberle/am-autotask/compare/v0.14.0...v0.14.1) (2026-11-04)


### Bug Fixes

* **autotask:** recognise rule rejections Autotask answers with HTTP 500 ([#72](https://github.com/andrewheberle/am-autotask/issues/72)) ([28ada0f](https://github.com/andrewheberle/am-autotask/commit/28ada0fc51744aaec437ca7f2098c699f7991155))
* **templates:** word every ticket and note in one module ([#68](https://github.com/andrewheberle/am-autotask/issues/68)) ([f5e313a](https://github.com/andrewheberle/am-autotask/commit/f5e313acb17cd4e6f3b410edb2b910178e6402e4))

## [0.14.0](https://github.com/andrewheberle/am-autotask/compare/v0.13.0...v0.14.0) (2026-11-03)


### Features

* **templates:** show dashboard_url annotations in tickets and notes ([#65](https://github.com/andrewheberle/am-autotask/issues/65)) ([2c3a95d](https://github.com/andrewheberle/am-autotask/commit/2c3a95d4acadc76cb760191e86dce6c610f6fd66))

## [0.13.0](https://github.com/andrewheberle/am-autotask/compare/v0.12.0...v0.13.0) (2026-11-02)


### Features

* **cli:** add long help and generated command reference ([#57](https://github.com/andrewheberle/am-autotask/issues/57)) ([0b0f55b](https://github.com/andrewheberle/am-autotask/commit/0b0f55b6311ccf7eab06d2c960b332d154a239ad))
* publish .deb packages to an apt repository ([#59](https://github.com/andrewheberle/am-autotask/issues/59)) ([e1f0aef](https://github.com/andrewheberle/am-autotask/commit/e1f0aefa60b6f0334f313bb5bc62415ccf1a4c6b))

## [0.12.0](https://github.com/andrewheberle/am-autotask/compare/v0.11.0...v0.12.0) (2026-11-02)


### Features

* **container:** use ccgr.dev/chainguard/static image ([#53](https://github.com/andrewheberle/am-autotask/issues/53)) ([f1a07e4](https://github.com/andrewheberle/am-autotask/commit/f1a07e4d8719b8fe855f6b356af1d6ec16beb6f9))


### Bug Fixes

* **deps:** update module github.com/prometheus/alertmanager to v0.34.2 ([#51](https://github.com/andrewheberle/am-autotask/issues/51)) ([f41cdb6](https://github.com/andrewheberle/am-autotask/commit/f41cdb62ee32f92f7e52c37a6ab3d915c72fd71f))
* **deps:** update module go.opentelemetry.io/proto/otlp to v1.11.1 ([#52](https://github.com/andrewheberle/am-autotask/issues/52)) ([b992c3b](https://github.com/andrewheberle/am-autotask/commit/b992c3b23525a9aa78d0fab9fd5473c01eea1168))

## [0.11.0](https://github.com/andrewheberle/am-autotask/compare/v0.10.0...v0.11.0) (2026-10-24)


### ⚠ BREAKING CHANGES

* rename orphaned_tickets_completed_total to orphaned_tickets_handed_over_total ([#46](https://github.com/andrewheberle/am-autotask/issues/46))

### Features

* rename orphaned_tickets_completed_total to orphaned_tickets_handed_over_total ([#46](https://github.com/andrewheberle/am-autotask/issues/46)) ([b2d047c](https://github.com/andrewheberle/am-autotask/commit/b2d047c50515d1ebd4e9456dadb9d8ac43fa2a26))
* reopen tickets awaiting closure when their alert group fires again ([#44](https://github.com/andrewheberle/am-autotask/issues/44)) ([67313b7](https://github.com/andrewheberle/am-autotask/commit/67313b7a7211dc78ca668f5e3c3342683da49a41))

## [0.10.0](https://github.com/andrewheberle/am-autotask/compare/v0.9.0...v0.10.0) (2026-10-19)


### Features

* run multiple replicas in Kubernetes with leader election ([#38](https://github.com/andrewheberle/am-autotask/issues/38)) ([da71569](https://github.com/andrewheberle/am-autotask/commit/da715698b2fc586b9b5a12f4103503982b835454))

## [0.9.0](https://github.com/andrewheberle/am-autotask/compare/v0.8.0...v0.9.0) (2026-10-19)


### Features

* clearer default ticket titles, note titles and times ([#36](https://github.com/andrewheberle/am-autotask/issues/36)) ([9b7bd66](https://github.com/andrewheberle/am-autotask/commit/9b7bd664fc8a848aca598ee5cdea15fa41aa5532))
* **examples:** add Grafana dashboard ([#33](https://github.com/andrewheberle/am-autotask/issues/33)) ([f1ad931](https://github.com/andrewheberle/am-autotask/commit/f1ad931a07ff5ca20aec035743296f6b99c58574))
* let operators override ticket wording with Go templates ([#35](https://github.com/andrewheberle/am-autotask/issues/35)) ([66fd390](https://github.com/andrewheberle/am-autotask/commit/66fd3901ffc901721aae55870d3c1535cfeafd51))
* link recurring tickets through Autotask problem tickets ([#37](https://github.com/andrewheberle/am-autotask/issues/37)) ([9532328](https://github.com/andrewheberle/am-autotask/commit/9532328f91102484d40578b04fa00139b8839921))

## [0.8.0](https://github.com/andrewheberle/am-autotask/compare/v0.7.0...v0.8.0) (2026-10-19)


### Features

* set the work type of new tickets ([#29](https://github.com/andrewheberle/am-autotask/issues/29)) ([5311d9f](https://github.com/andrewheberle/am-autotask/commit/5311d9f8124c58286862ee580c6231b8ec254cf8))

## [0.7.0](https://github.com/andrewheberle/am-autotask/compare/v0.6.0...v0.7.0) (2026-10-19)


### Features

* let ticket priority follow alert group severity ([#27](https://github.com/andrewheberle/am-autotask/issues/27)) ([e3549d4](https://github.com/andrewheberle/am-autotask/commit/e3549d49807ab0ed8cbf1feaa5d3f899ce534613))

## [0.6.0](https://github.com/andrewheberle/am-autotask/compare/v0.5.0...v0.6.0) (2026-10-19)


### Features

* link alert runbooks in ticket descriptions and notes ([#23](https://github.com/andrewheberle/am-autotask/issues/23)) ([2bd6b70](https://github.com/andrewheberle/am-autotask/commit/2bd6b70b4a4c2566f85b7439f64f58e0ab02d7b1))


### Bug Fixes

* send company ID 0 when creating tickets ([#25](https://github.com/andrewheberle/am-autotask/issues/25)) ([0ed0e4e](https://github.com/andrewheberle/am-autotask/commit/0ed0e4e203298eca201fa9020544da72bcce986e))

## [0.5.0](https://github.com/andrewheberle/am-autotask/compare/v0.4.0...v0.5.0) (2026-10-18)


### ⚠ BREAKING CHANGES

* run the receiver as the serve subcommand ([#16](https://github.com/andrewheberle/am-autotask/issues/16))

### Features

* add lookup command for Autotask picklist and company IDs ([#18](https://github.com/andrewheberle/am-autotask/issues/18)) ([2d87dd6](https://github.com/andrewheberle/am-autotask/commit/2d87dd64708d6047700255c9969c3d5df2ac46a8))
* list valid values when a configured ID is rejected ([#19](https://github.com/andrewheberle/am-autotask/issues/19)) ([d00a7db](https://github.com/andrewheberle/am-autotask/commit/d00a7dbceea0e5313d2426154f15d35d034b7e10))
* run the receiver as the serve subcommand ([#16](https://github.com/andrewheberle/am-autotask/issues/16)) ([4c2b553](https://github.com/andrewheberle/am-autotask/commit/4c2b5530ec785b83cd2f51a910a1ff692d8579d6))


### Bug Fixes

* allow your own company (ID 0) as the catch-all company ([#20](https://github.com/andrewheberle/am-autotask/issues/20)) ([a10e967](https://github.com/andrewheberle/am-autotask/commit/a10e96705326d6a1d955d77ea925f7c48d83cc98))
* print command errors as readable text ([#21](https://github.com/andrewheberle/am-autotask/issues/21)) ([10cd281](https://github.com/andrewheberle/am-autotask/commit/10cd281676c9214286d3c7186cfb6ad30f4da678))

## [0.4.0](https://github.com/andrewheberle/am-autotask/compare/v0.3.0...v0.4.0) (2026-10-17)


### Features

* add OpenTelemetry tracing of notifications ([#13](https://github.com/andrewheberle/am-autotask/issues/13)) ([0f47630](https://github.com/andrewheberle/am-autotask/commit/0f47630cac40b9a680e5e0db0eceab18d8a93c1f))

## [0.3.0](https://github.com/andrewheberle/am-autotask/compare/v0.2.0...v0.3.0) (2026-10-17)


### Features

* add catch-all, readiness, selector validity and latency metrics ([#10](https://github.com/andrewheberle/am-autotask/issues/10)) ([a5810d4](https://github.com/andrewheberle/am-autotask/commit/a5810d4b443a4c257e7976d2f06c102956caa6d8))

## [0.2.0](https://github.com/andrewheberle/am-autotask/compare/v0.1.0...v0.2.0) (2026-10-17)


### Features

* hand alerts over from orphaned tickets ([#7](https://github.com/andrewheberle/am-autotask/issues/7)) ([071977d](https://github.com/andrewheberle/am-autotask/commit/071977d88aa41580d7b700f9260a969d868f8e22))

## [0.1.0](https://github.com/andrewheberle/am-autotask/compare/v0.0.1...v0.1.0) (2026-10-17)


### Features

* initial receiver implementation ([#1](https://github.com/andrewheberle/am-autotask/issues/1)) ([9becc70](https://github.com/andrewheberle/am-autotask/commit/9becc7074ff151e4ca99b1eb925c31ce3d20c4b4))


### Bug Fixes

* **dockerfile:** add expose line for port ([#3](https://github.com/andrewheberle/am-autotask/issues/3)) ([3e99bad](https://github.com/andrewheberle/am-autotask/commit/3e99baddf26e7ff135bb292d60691f03d8cf7c40))
