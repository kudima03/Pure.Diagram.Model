# Changelog

All notable changes to Pure.Diagram.Model are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [0.1.0-preview.3.0.0] — 2026-12-18

### Changed

- **Breaking:** dependency on `Pure.Primitives` bumped from `3.8.0` to
  `4.1.0`, whose primitives throw `NotSupportedException` from `Equals`.
  The records here compare their members, so comparing two different
  instances of the same record type that hold these primitives now throws
  too, even when both share the same members. Previously the result was
  `true` only for shared members and `false` for equal values held in
  different primitives. This affects:
  - `Equals`, `==` and `!=` on `Diagram`, `DiagramSeries` and `DiagramType`,
    and on every predefined diagram type, whose `Name` is such a primitive:
    compare the underlying values instead, e.g.
    `a.Name.TextValue == b.Name.TextValue`.
  - APIs that call `Equals` internally, such as `List<T>.Contains`.

  Comparing an instance with itself, with `null` or with another record type
  still works. `GetHashCode` and `ToString` already threw and are unchanged.

## [0.1.0-preview.2.0.0] — 2026-12-17

### Added

- **`DiagramSeries.Color`** — `IString` property holding the series color
  as a hex string in `#RRGGBB` form, implementing the `Color` member of
  `IDiagramSeries`. The value is stored as given, with no format
  validation.

### Changed

- **Breaking:** the `DiagramSeries` constructor takes a third, required
  `color` argument — `DiagramSeries(label, source, color)`. The
  two-argument constructor is removed; callers must pass a color.
- Dependency on `Pure.Diagram.Model.Abstractions` bumped to
  `0.1.0-preview.2.0.0`.

## [0.1.0-preview.1.2.0] — 2026-11-11

### Added

- .NET 11 (`net11.0`) added as a target framework alongside `net7.0`,
  `net8.0`, `net9.0` and `net10.0`.

### Changed

- Dependency on `Pure.Diagram.Model.Abstractions` bumped to
  `0.1.0-preview.1.1.0`.
- Dependency on `Pure.Primitives` bumped to `3.8.0`.
- Tests and CI now run on the .NET 11 SDK.

## [0.1.0-preview.1.1.0] — 2026-10-23

### Added

- Predefined diagram types — parameterless sealed records implementing
  `IDiagramType` with a fixed lowercase `Name`, giving consumers a
  closed set of known diagram type names:
  - **`PieDiagramType`** — `pie`.
  - **`DonutDiagramType`** — `donut`.
  - **`RoseDiagramType`** — `rose`.
  - **`FunnelDiagramType`** — `funnel`.
  - **`TreemapDiagramType`** — `treemap`.
- Dependency on `Pure.Primitives` `3.7.0` for the fixed names.
- `README.md` is now packed into the NuGet package.

### Changed

- The assembly version is now derived from the release tag's major
  version (`0.0.0.0` for `0.x` releases) instead of the SDK default
  `1.0.0.0`; the file version is the tag's numeric part.

## [0.1.0-preview.1.0.0] — 2026-04-19

### Changed

- **Breaking:** `Series` renamed to `DiagramSeries`, and its abstraction
  `ISeries` to `IDiagramSeries`. `Diagram.Series` and the corresponding
  constructor parameter changed from `IEnumerable<ISeries>` to
  `IEnumerable<IDiagramSeries>`.
- Package validation enabled (`EnablePackageValidation`) with baseline
  version `0.1.0-preview.0.1.0`, guarding against future breaking API
  changes.
- Dependency on `Pure.Diagram.Model.Abstractions` bumped to
  `0.1.0-preview.1.0.0`.

## [0.1.0-preview.0.1.0] — 2026-02-09

### Added

- Initial release of the model.
- **`Diagram`** — sealed record implementing `IDiagram`, composed of
  `Title`, `Description`, `Type` (`IDiagramType`), and `Series`
  (`IEnumerable<ISeries>`).
- **`DiagramType`** — sealed record implementing `IDiagramType`, wrapping
  a `Name` (`IString`).
- **`Series`** — sealed record implementing `ISeries`, with `Label` and
  `Source` (`IString`).
- NuGet package metadata (license, project URL, authors) and a reference
  to `Pure.Diagram.Model.Abstractions`.
