# AGENTS.md

A map of this repository for agents and contributors; the detail is in the
files it points to. Workflow conventions — branches, pull requests, task
references, the version scheme — live in
[laugga/ops](https://github.com/laugga/ops).

## Commands

`make help` lists every target, and the make guide in
[laugga/ops-templates](https://github.com/laugga/ops-templates/blob/main/docs/make.md) says what each means. **Run `make check test` before each push**; CI runs
it on every pull request into `dev` and `main`, as one job, `Build and test`, the check *Require CI* requires. Each step prints one line, and a
step that fails prints its errors and the path of its log in `build/logs/`.
`TEST_DEVICE='iPhone 17' make test` picks the simulator; the default is the
newest numbered iPhone installed.

## Where it came from

Made before the template, and brought under
[laugga/ops-templates](https://github.com/laugga/ops-templates) as the kind
`library-swift`, with every name an answer from the repository's row.
`.copier-answers.yml` is Copier's: edit it only through Copier. The template's
files are never edited here, and one that differs from its kind's is reported
as a warning: a change every repository of this kind should get is a pull
request to ops-templates and arrives with `copier update`, and one only this
repository needs goes in its own files.

## This repository

`kinetic-text-kit-ios` is Kinetic Text Kit, a public Swift package with the
module `KineticTextKit`: a `CAShapeLayer` that draws text as a path and
animates between strings and fonts, and the controls built on it. Its Example
app, `KineticTextKitExample`, is what a reviewer installs to see it on a
device. Every name is the row's
([ops-templates' names](https://github.com/laugga/ops-templates/blob/main/docs/names.md)), and every bundle identifier is under
`com.laugga.kinetic-text-kit`: the Example app's is
`com.laugga.kinetic-text-kit-example`, and its display name is
*KineticTextKit*.

**A merge from `dev` into `main` ships**: the Lightmate app tracks `main`, not
a tag. [`docs/architecture.md`](docs/architecture.md) → *The public API*.
**The repository is public**: no secrets, no internal URLs, and nothing
specific about the private repositories that use it.

## Layout

| Path | What it is |
|---|---|
| `Package.swift` | The package, with no dependencies and no declared `platforms:` ([architecture](docs/architecture.md) → *The platform*) |
| `Sources/KineticTextKit/`, `Tests/KineticTextKitTests/` | The library, one type per file, and its tests, which run at the root: the Example scheme has no testables |
| `Example/` | The Example app, its scheme `Example`; it has its own `Makefile`, and the root's `deploy-preview` delegates to it. Its _Write Version_ build phase alone sets its version |
| `Example/KineticTextKitExample/Catalog/`, `Example/KineticTextKitExample/Scenarios/` | What a reviewer can inspect, and one file per state worth reviewing, grouped by type; a file added there is picked up |
| `Example/KineticTextKitExample/Resources/` | What ships in the Example app: `Assets.xcassets`, and `PrivacyInfo.xcprivacy`, which declares each required-reason API the app and `KineticTextKit` use (none today) |
| `Example/Support/` | What only the build reads: `KineticTextKitExample-Info.plist`, the Example app's Info.plist, which the build never generates; `Team.xcconfig`, the Apple team; and the export options |
| `docs/` | [The library's design and its traps](docs/architecture.md), and [the try-it build](docs/deployment.md) |
| `make/`, `scripts/` | The targets, and the scripts they run, from ops-templates: never edit; `Makefile` includes `make/` and adds this repository's own |
| `CLAUDE.md` | The one line that loads this file into every Claude Code session; from ops-templates: never edit |
| `.swiftlint.yml` | The lint configuration; a rule of this repository's own goes under `custom_rules`, with a message that says what it holds and why |
| `.swiftlint-baseline.json` | The findings the library came with, in `KineticTextLayer.swift`, `LAUPathSwitch.swift` and `LAUSwitch.swift`, written by `make lint-baseline-update`; it only shrinks. A length finding is frozen by its exact count, so one line more or less there fails `make lint` again: split the file, or write the baseline again |
| `.coverage-floor` | The line coverage `make test` holds; `make coverage-floor-update` raises it |
| `.github/workflows/` | `ci.yml`, the gate |

## The gate

**The gate is a Mac, as everything in `Sources/` imports UIKit**: `ci.yml`, with
`make check test` running `xcodebuild` on an iOS Simulator. `swift build` fails
here with `no such module 'UIKit'`, and is not meant to work. The gate covers
the package, not the Example app: run `make -C Example build` when you change
either, as it is the check that the public API still works for a consumer.

**A change to a component changes its scenario with it**:
[`docs/architecture.md`](docs/architecture.md) → *The Example app*.
