# DalaMock.Samples

---

DalaMock is a framework for developing and testing [Dalamud](https://github.com/goatcorp/Dalamud) plugins outside of FFXIV. It provides a standalone ImGui host that loads your plugin against mock or real Dalamud service implementations, enabling UI iteration, unit testing, and service wiring without needing the game running.

The typical setup involves three projects alongside your main plugin: a `*.Mock` executable project that boots DalaMock with your plugin loaded, an optional test project that exercises your services in isolation, and your real plugin project which remains unchanged and deployable as a normal Dalamud plugin.

#### DalaMock.Sample

A minimal Dalamud plugin demonstrating the `HostedPlugin` pattern with commands, configuration, and ImGui windows

#### DalaMock.Sample.Mock

The standalone mock runner for `DalaMock.Sample`, showing how to substitute `IPluginLog` and `ISigScanner` and launch the mock UI

#### DalaMock.Sample.Tests

xUnit tests for `DalaMock.Sample` that bootstrap the full DI host without the game, demonstrating how to write service-level unit tests against a real container