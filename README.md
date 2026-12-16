# Kinetic Text Kit

Text that moves: the Swift package `KineticTextKit` draws text as a bezier
path and animates between strings, fonts and weights, with the UIKit and
SwiftUI controls built on it. The Lightmate app uses it, and an Example app
shows each piece on a device.

## What it does

- `KineticTextLayer`: a `CAShapeLayer` that renders text as a path, and
  animates a change of `text` or `font`
- `LAUTextView` and `LAULabel`: the layer in a `UIView`, and in SwiftUI
- `LAUSwitch` and `LAUPathSwitch`: toggles whose titles, or whose shape,
  animate as they flip
- `KineticTextKitDynamicItem`: the layer as a `UIDynamicItem`, for UIKit
  Dynamics
- The Example app lists a scenario for each meaningful configuration of each
  type, and `make deploy-preview` sends it to testers

Some components exist ahead of any use: the kit is semi-experimental.

## Getting started

Run `make` to see every command, and `make run` to
launch the Example app on a simulator.

## Learn more

- [`AGENTS.md`](AGENTS.md): how to work in this repository, for people and agents
- [`docs/`](docs): how it is built and released

## License

MIT, in [`LICENSE`](LICENSE).
