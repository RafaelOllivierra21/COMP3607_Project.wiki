# SOLID Principles

How the design of the plugin follows each of the five SOLID principles. The design pattern pages ([Observer](Observer-Pattern), [Facade](Facade-Pattern), [Strategy](Strategy-Pattern), [Template Method](Template-Method-Pattern) and [Command](Command-Pattern)) have more detail for their own classes.

## S: Single Responsibility

A class should have one reason to change.

| Class | Its one job |
|---|---|
| `CompileMonitor` | Turn BlueJ compile callbacks into events |
| `RunMonitor` | Turn BlueJ run callbacks into events |
| `ClassMonitor` | Turn class changes into events |
| `EditorMonitor` | Sample the open editors and record edits and idle time |
| `EventBuffer` | Store events safely for several threads |
| `TelemetryEvent` | Hold one event. It never changes after it is created |
| `ErrorCodes` | Map a compiler message to an error code and back to a label |
| `ExportCommand` | Run one export job |
| `ExportRunner` | Run export jobs one at a time on a background thread |

`TelemetryExtension` records project open and close as well as wiring everything together, so it does slightly more than one job.

## O: Open/Closed

Code should be open for extension and closed for modification.

- A new kind of event is handled by adding a new monitor and one registration line in `TelemetryExtension.startup()`. The existing monitors are not edited.
- A new report format is a new class that extends `AbstractExporter` and is added to the exporter list. The classes that run exports, `ExportCommand` and `ExportRunner`, do not change.
- A new compile error code is one new row in the table in `ErrorCodes`. This is a change to data, not to the lookup logic.

## L: Liskov Substitution

Subclasses must work wherever their parent type is expected.

- Any class that implements one of BlueJ's listener interfaces can be registered in place of another. `CompileMonitor`, `RunMonitor` and `ClassMonitor` are used this way.
- `JsonExporter` and `PdfExporter` can be used anywhere an `Exporter` is expected. `ExportCommand` runs every exporter in its list the same way.
- `TelemetryExtension` can be used wherever BlueJ expects an `Extension`.

## I: Interface Segregation

Classes should not be forced to depend on methods they do not use.

- `Exporter` has one method, `export`. `Command` has one method, `execute`.
- `CompileListener` is BlueJ's interface, and it forces `CompileMonitor` to implement `compileWarning()`, which it leaves empty because warnings are not reported. This is the one place where the principle is not fully met, and it is caused by the BlueJ API, not by our design.

## D: Dependency Inversion

High level code should depend on abstractions, not on concrete classes.

- The monitors depend on BlueJ's listener interfaces, not on how BlueJ calls them.
- `ExportCommand` and `TelemetryExtension` keep their exporters as a `List<Exporter>`, the interface.
- `ExportRunner` holds `Command` objects, the interface, so it can run any kind of job.
- Not fully met: the monitors depend on the concrete class `EventBuffer`, and `TelemetryExtension` creates `JsonExporter` and `PdfExporter` itself.
