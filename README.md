# Pure.Diagram.Model

Concrete implementations of the diagram domain model for the **Pure** ecosystem — immutable, AOT-compatible records implementing the `Pure.Diagram.Model.Abstractions` contracts.

[![.NET build & test](https://github.com/kudima03/Pure.Diagram.Model/actions/workflows/build-and-test.yml/badge.svg?branch=main)](https://github.com/kudima03/Pure.Diagram.Model/actions/workflows/build-and-test.yml)
[![Build and Deploy](https://github.com/kudima03/Pure.Diagram.Model/actions/workflows/publish-nuget.yml/badge.svg?branch=main)](https://github.com/kudima03/Pure.Diagram.Model/actions/workflows/publish-nuget.yml)
[![NuGet](https://img.shields.io/nuget/v/Pure.Diagram.Model)](https://www.nuget.org/packages/Pure.Diagram.Model)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Overview

`Pure.Diagram.Model` provides sealed record implementations of the diagram abstractions defined in [`Pure.Diagram.Model.Abstractions`](https://github.com/kudima03/Pure.Diagram.Model.Abstractions). Each type is immutable by construction and depends on [`IString`](https://github.com/kudima03/Pure.Primitives.Abstractions) from `Pure.Primitives.Abstractions` for all string-valued properties.

## Types

| Type | Implements | Description |
|------|-----------|-------------|
| `Diagram` | `IDiagram` | Root diagram record — holds title, description, type, and a series collection |
| `DiagramSeries` | `IDiagramSeries` | A data series with a label, source column binding, and color |
| `DiagramType` | `IDiagramType` | Named diagram type with an arbitrary name |
| `PieDiagramType` | `IDiagramType` | Predefined `pie` diagram type |
| `DonutDiagramType` | `IDiagramType` | Predefined `donut` diagram type |
| `RoseDiagramType` | `IDiagramType` | Predefined `rose` diagram type |
| `FunnelDiagramType` | `IDiagramType` | Predefined `funnel` diagram type |
| `TreemapDiagramType` | `IDiagramType` | Predefined `treemap` diagram type |

All types reside in the `Pure.Diagram.Model` namespace.

### Predefined diagram types

The predefined diagram types are parameterless records with a fixed lowercase `Name`, so consumers can rely on a known, closed set of names instead of free-form strings. Each one presents a diagram's series as one segment per labelled value:

| Type | `Name` | Shape |
|------|--------|-------|
| `PieDiagramType` | `pie` | Pie |
| `DonutDiagramType` | `donut` | Pie with a hollow centre |
| `RoseDiagramType` | `rose` | Nightingale rose — segment radius proportional to the value |
| `FunnelDiagramType` | `funnel` | Funnel |
| `TreemapDiagramType` | `treemap` | Flat treemap |

### Diagram series

`DiagramSeries` takes its members as constructor arguments, in order: `label`, `source`, `color`.
`Color` holds a hex color string in `#RRGGBB` form (for example `#1F77B4`). The record stores the value as given and does no format validation.

```csharp
IDiagramSeries series = new DiagramSeries(
    new String("Revenue"),
    new String("revenue"),
    new String("#1F77B4")
);
```

## Design Principles

- **Immutable** — all properties are init-only; values are set once in the constructor and never changed.
- **Composable** — `Diagram` aggregates `IDiagramType` and `IEnumerable<IDiagramSeries>`, all of which are abstractions.
- **AOT-compatible** — sealed records with no reflection or dynamic dispatch.
- **No structural equality** — `Pure.Primitives` throw `NotSupportedException` from `Equals`, `GetHashCode` and `ToString`, so a record holding them throws as well when it is hashed, printed or compared with another instance of its type. Compare the underlying values instead, e.g. `a.Name.TextValue == b.Name.TextValue`.

## Dependencies

- [`Pure.Diagram.Model.Abstractions`](https://github.com/kudima03/Pure.Diagram.Model.Abstractions) — diagram domain interfaces
- [`Pure.Primitives.Abstractions`](https://github.com/kudima03/Pure.Primitives.Abstractions) — `IString` interface
- [`Pure.Primitives`](https://github.com/kudima03/Pure.Primitives) — `String`, used for the fixed names of the predefined diagram types
