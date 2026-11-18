# Class Diagram

## Whole system

![Class diagram of the whole system](images/overall-class-diagram.png)

The classes live in two Java packages. The telemetry collection classes are in `comp3607.telemetry`, and the report classes are in its sub-package `comp3607.telemetry.report`.

### How to read it

| Symbol | Meaning |
|---|---|
| Solid line with a filled diamond | Composition: the class creates and owns the other (`TelemetryExtension` owns the `EventBuffer`) |
| Solid line with a hollow diamond | Aggregation: the class holds the other (`ExportRunner` holds a queue of `Command` objects) |
| Solid line with an open arrow | Association: the class keeps a reference to the other (each monitor keeps the `EventBuffer`) |
| Dotted line with an open arrow | Dependency: the class creates or uses the other (`TelemetryExtension` creates the monitors) |
| Dotted line with a hollow triangle | Implements an interface (`ExportCommand` implements `Command`) |
| Solid line with a hollow triangle | Extends a class (`JsonExporter` extends `AbstractExporter`) |

Types that belong to BlueJ or to Java itself (for example `Extension`, `MenuGenerator`, `Runnable`) are left out so the diagram only shows our own classes. To keep it readable, a few minor dependencies are also not drawn: `TelemetryExtension`, `TelemetryMenu` and `AutosaveTimer` each hold the list of `Exporter` objects, and `TelemetryExtension` also creates an `ExportCommand` for the final report when BlueJ closes.

### What each part does

| Part | Classes | Responsibility |
|---|---|---|
| Entry point | `TelemetryExtension` | Creates and connects everything. See [Facade Pattern](Facade-Pattern). |
| Collecting | `ClassMonitor`, `CompileMonitor`, `RunMonitor`, `EditorMonitor` | Turn what BlueJ reports into events. See [Observer Pattern](Observer-Pattern). |
| Storing | `EventBuffer`, `TelemetryEvent` | Hold the recorded events. |
| Exporting | `Exporter`, `AbstractExporter`, `JsonExporter`, `PdfExporter` | Write the JSON and PDF files. See [Strategy Pattern](Strategy-Pattern) and [Template Method Pattern](Template-Method-Pattern). |
| Running exports | `Command`, `ExportCommand`, `ExportRunner`, `AutosaveTimer`, `TelemetryMenu` | Run export jobs on a background thread. See [Command Pattern](Command-Pattern). |
| Summarising | `SessionAggregator`, `SessionSummary`, `DetailParser` | Work out totals from the events for the reports. |
| Error codes | `ErrorCodes` | Turn compiler messages into error codes. |

## Telemetry collection classes in detail

![Class diagram of the telemetry collection classes](images/part1-class-diagram.png)

`ClassMonitor` and `EditorMonitor` also implement `Runnable`, because each runs on its own thread every 5 seconds. `EditorState` is a small class nested inside `EditorMonitor`. Every field and method is described in [API Reference: Part 1](API-Reference-Part-1).

## Diagrams for each design pattern

| Pattern | Diagram |
|---|---|
| Observer | [Observer Pattern](Observer-Pattern) |
| Facade | [Facade Pattern](Facade-Pattern) |
| Strategy | [Strategy Pattern](Strategy-Pattern) |
| Template Method | [Template Method Pattern](Template-Method-Pattern) |
| Command | [Command Pattern](Command-Pattern) |
