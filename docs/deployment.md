# Deployment

**`make deploy-preview` builds the Example app and uploads it to Firebase App
Distribution**, so a pull request can carry a link a reviewer installs on a
phone. It is the only deploy: the library itself ships by a merge into `main`
([architecture.md](architecture.md) → *The public API*). The recipe is the
template's, in `Example/make/deploy.mk`. Push first: it refuses uncommitted or
unpushed work.

## What it builds

The `Example` scheme, Debug, signed for development with automatic signing and
the team in `Example/Support/Team.xcconfig`, exported with
`Example/Support/ExportOptions.plist` (`method = debugging`). **Only devices
registered in that Apple team can install it**; a new tester's device is
registered there by hand. The version comes from `scripts/version.sh`, which
the project's _Write Version_ build phase runs on the built app's property
list, so a build changes no tracked file.

## Where it goes

The Lightmate Development project, to the app *KineticTextKit*, registered for
`com.laugga.kinetic-text-kit-example`, and the group `internal`; the ids are
the `firebase_development_*` answers in `.copier-answers.yml`, which
`Example/make/deploy.mk` holds and `make deploy-info` prints. The Example app
links no Firebase SDK, so there is no Firebase configuration file: vendoring
one would commit a project-wide key this public repository has no use for. Add
it only if the app starts using the SDK.

- **A registered bundle identifier never changes.** A new one is a new app
  registration.
- **The nickname can**, and stays the same as the Example's display name.

## What it needs

Once per machine, none of it committed:

- Xcode signed in with an account on the Apple team.
- The `firebase` CLI with access to the project, by its own login or, on the ops
  host, a service account's key. The upload is billed to the project it goes to
  (`GOOGLE_CLOUD_QUOTA_PROJECT`, set by the recipe). Without that, a service
  account's call is billed to its own project and fails with a 403 that names
  that project; enabling the API there is the wrong fix (LM-699).
- The `internal` group, which the deploy never creates.
