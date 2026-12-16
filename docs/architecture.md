# Architecture

How Kinetic Text Kit is put together, who depends on it, and what has gone
wrong here before.

## The parts

A Swift package with one library, and an iOS app that shows it working.

| Part | Is | May use |
|---|---|---|
| `Sources/KineticTextKit/` | the library | UIKit, SwiftUI |
| `Tests/KineticTextKitTests/` | its tests | the library |
| `Example/` | the Example app, one scenario a screen | the library's public API, UIKit, SwiftUI |

## The components

**`KineticTextLayer.swift` is the core; the rest builds on it.** The library is
semi-experimental: some components exist ahead of any use, so one being here
says nothing about whether the Lightmate app uses it.

| Type | What it is |
|---|---|
| `KineticTextLayer` | A `CAShapeLayer` that draws text as a path, and animates `text` and `font` |
| `LAUTextView` | A `UIView` hosting a `KineticTextLayer` |
| `LAULabel` | A SwiftUI `UIViewRepresentable` over the text view, iOS 14 and later |
| `LAUSwitch` | A `UIControl` toggle with animated text titles |
| `LAUPathSwitch` | A path-morphing toggle, its state an `LAUPathSwitchToggleState` |
| `KineticTextKitDynamicItem` | A `UIDynamicItem` adapter, for UIKit Dynamics |

`HapticFeedback.swift` is internal (`HapticFeedbackPlaying`,
`HapticFeedbackPlayer`), and only the switches use it.

**The `LAU` prefix is historical**: the module was `LAUTextLayer` before it was
renamed. Existing types keep it; a new type does not need it.

## Patterns

- **Layer-backed drawing**: the text is a `CGPath` built from Core Text glyph
  runs and set on a `CAShapeLayer`, so a change of string or font is a path
  animation.
- **Wrapper views**: `LAUTextView` and `LAUSwitch` host `KineticTextLayer`s
  rather than subclassing a UIKit text view. `LAUPathSwitch` is the exception:
  it morphs between paths of its own, which `LAUPathSwitchToggleState` holds as
  literal curve data.

## The public API

**The library is consumed by the Lightmate app off its `main` branch, so its
surface is a contract.** Nothing is tagged: what is merged from `dev` into
`main` is what the app resolves next, and moving the app onto that revision is
a change in the app's repository.

- Renaming or removing a `public` symbol breaks the app on its next resolve,
  with no version to hold it back. Check the app's use before changing one, and
  the pull request says so.
- The lint baseline holds `LAUSwitch.Configuration.Style.TitleStyle`'s nesting
  rather than flattening it, as that type is public.

## The platform

**`Package.swift` declares no `platforms:`**, so SwiftPM's default floor for
its tools version applies, and anything newer is behind `@available`, as
`LAULabel` is. That default moves with the toolchain, so a real floor is raised
deliberately in `Package.swift`, after checking the app's own target. The
Example app is iOS 17.

**Xcode Cloud cannot gate a package**: it needs an app or framework target, so
the gate is GitHub Actions on a Mac.

## The Example app

It builds against the package by local path, so it shows the working tree and
not `main`, and it uses the public API only: never `@testable import`, and
never a wider API to suit a scenario. A scenario that cannot be written against
the public surface is worth knowing, not working around. Sections of its
catalog are the public types.

To show a change:

1. Add a file under `Example/KineticTextKitExample/Scenarios/<Type>/`, with a
   `#Preview` of itself.
2. Register it in `Catalog.sections`, in `Catalog.swift`, with a title and a
   line saying what the scenario is for.

The directory is synchronized with the project, so a new file is in the target
once it is on disk.

## Traps

- **The app is pinned to light appearance** (`UIUserInterfaceStyle`, in its
  Info.plist). The components' default colours are black `CGColor`s, so they do
  not follow dark mode.
- **`LAULabel` draws on its top edge.** It never gives its text layer a frame,
  so the text is laid out against a height of zero. The scenarios show that as
  it is rather than hiding it.
- **A `KineticTextLayer` lays its path out against its own frame** at the
  moment `text`, `font` or `contentMode` is set, and a `CALayer` does not
  resize with the view it was added to. So a consumer sets the frame before the
  content, and sets the content again when the frame changes. The
  `KineticTextLayer` scenarios each do that in the open; `TextViewStage` does it
  once for the `LAUTextView` section.
- **A scenario's frame work belongs in a view's `layoutSubviews`**, not the view
  controller's `viewDidLayoutSubviews`, which runs before
  `ScenarioViewController`'s stack view has sized what it arranges. A layer laid
  out against those zero bounds never recovers. `LayoutReportingView` only
  hands that moment back to the scenario.
- **Do not name the Example target after the library.** Its intermediates would
  share a directory with the package target's, which Xcode refuses with
  *Multiple commands produce*.
