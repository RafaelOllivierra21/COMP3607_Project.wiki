# BlueJ Telemetry Plugin

A BlueJ extension that records what a student does while coding (opening projects, creating classes, editing, compiling and running programs) and turns it into a **JSON file** and a **PDF report**.

COMP3607 Object Oriented Programming II, Group Project, 2026/2027 Semester 1.
Built with Java 21 and Maven for BlueJ 6.0.1, using the BlueJ Extensions API. Tested with JUnit 5.
Repository: https://github.com/RafaelOllivierra21/COMP3607_Project

## Contents

| Page | What is in it | Written by |
|---|---|---|
| [Setup and How to Run](Setup-and-How-to-Run) | Building the jar, installing it in BlueJ, using the Tools menu | Rafael |
| [Class Diagram](Class-Diagram) | UML class diagram of the whole system | Team |
| [API Reference: Part 1](API-Reference-Part-1) | Every class, field and method of the telemetry collection code | Jon-Paul |
| [API Reference: Report](API-Reference-Report) | Every class, field and method of the report package | Rafael |
| [Observer Pattern](Observer-Pattern) | How the plugin listens to BlueJ | Jon-Paul |
| [Facade Pattern](Facade-Pattern) | `TelemetryExtension` as the single entry point | Jon-Paul |
| [Strategy Pattern](Strategy-Pattern) | `Exporter`, `JsonExporter`, `PdfExporter` | Rafael |
| [Template Method Pattern](Template-Method-Pattern) | `AbstractExporter` | Rafael |
| [Command Pattern](Command-Pattern) | `Command`, `ExportCommand`, `ExportRunner` | Rafael |
| [SOLID Principles](SOLID-Principles) | How the design follows SOLID | Team |
| [Testing](Testing) | Test suite, coverage, how to run it | Kris |
| [Demo Video](Demo-Video) | Walkthrough of the plugin and the tests | Team |

## Project purpose

Teachers of introductory programming cannot see how students actually work, only the finished program. This plugin runs inside BlueJ, the editor used in Object Oriented Programming 1, and collects telemetry about how a student creates a Java project: when they create and edit classes, how often their code compiles and which errors they hit, and what happens when they run it. At the end of a session it produces a time-stamped JSON file and a PDF report that summarise the work.

## Team and roles

| Member | Student ID | Role | Contributions |
|---|---|---|---|
| Jon-Paul Auguste | `[student ID]` | Telemetry data collection | The BlueJ listeners and samplers (`ClassMonitor`, `CompileMonitor`, `RunMonitor`, `EditorMonitor`), `EventBuffer`, `TelemetryEvent`, `ErrorCodes` and the plugin entry point `TelemetryExtension`. JavaDoc for these classes. This page and the Observer, Facade and API Reference: Part 1 pages. |
| Rafael Ollivierra | `[student ID]` | JSON and PDF reporting | The `report` package: the exporters (JSON and PDF), the Tools menu item, the 60 second autosave and the final report on close. Setup, Strategy, Template Method and Command pages and the use case demos. |
| Kristopher Boodoosingh | `[student ID]` | Testing and quality | JUnit tests and JaCoCo code coverage. The Testing page and the test suite part of the video. |

## Scope

### Objectives

1. **Collect telemetry from BlueJ** while the student works:
   - project and class lifecycle: projects opened and closed, classes created, renamed and deleted;
   - editor interactions: how often the code in an open editor changes, and when an editor sits unchanged for two minutes (idle);
   - compilation events: when a compile starts, whether it succeeds or fails, and every compile error with an error code, message and line number;
   - execution events: each method or constructor run, how it ended (normal, exception or terminated) and its result;
   - method definitions: the methods found in a class each time it compiles successfully.
2. **Store the events safely.** Several threads record events at the same time, so they all go into one thread-safe buffer.
3. **Export the data.** Write a clean, time-stamped JSON file with session information (student ID placeholder, session start, end and duration, active and idle time, total and successful compilations, error counts, run summary and every event), and a PDF report with a table of active versus idle time, a table and bar chart of compile errors by code, and a timeline of class and method creation.
4. **Export automatically and on demand.** From the BlueJ Tools menu at any time, as a JSON autosave every 60 seconds in case BlueJ crashes, and as a final report when BlueJ closes.
5. **Meet the engineering requirements.** Java, Maven, a GitHub repository, at least three design patterns (not Singleton), SOLID design and a JUnit 5 test suite with at least 75% code coverage.

### Known limitations

- BlueJ does not give the name of the method for constructors, exceptions or terminated runs, so those runs are recorded with the method name `unknown`.
- BlueJ has no event for typing, so editors are sampled every 5 seconds. The plugin can tell that the text changed, but not how fast the student typed.
- New classes are found by comparing the class list every 5 seconds, so a class that is created and deleted within the same 5 seconds is missed.
- `IDLE` events are recorded per class, so an editor left open while the student types in another class still produces one. The report does not use them. It counts any gap of 2 minutes or more between edits as idle time.

## How the plugin works

```
 BlueJ --calls back--> ClassMonitor ---+
 BlueJ --calls back--> CompileMonitor -+
 BlueJ --calls back--> RunMonitor -----+--> EventBuffer --> ExportCommand --> JSON and PDF files
 EditorMonitor (samples editors) ------+         ^
                                                 |
                  TelemetryExtension creates and connects everything
```

1. **Collect.** `ClassMonitor`, `CompileMonitor` and `RunMonitor` register with BlueJ and are called back when something happens. `EditorMonitor` samples the open editors on its own thread. `TelemetryExtension` records project open and close.
2. **Store.** Every monitor writes a `TelemetryEvent` into the shared `EventBuffer`.
3. **Export.** An `ExportCommand` takes a snapshot of the buffer, works out the totals and writes the JSON and PDF files. One background thread, `ExportRunner`, runs these jobs so BlueJ never freezes.

### Events recorded

| Event type | When it happens | Detail stored | Recorded by |
|---|---|---|---|
| `PROJECT_OPEN` | A project is opened | Project name | `TelemetryExtension` |
| `PROJECT_CLOSE` | A project is closed | Project name | `TelemetryExtension` |
| `CLASS_CREATE` | A new class appears | Class name | `ClassMonitor` |
| `CLASS_RENAME` | A class is renamed | `OldName -> NewName` | `ClassMonitor` |
| `CLASS_DELETE` | A class is removed | Class name | `ClassMonitor` |
| `METHOD_DEFINED` | A class compiles successfully | `ClassName.methodName`, once for each method | `ClassMonitor` |
| `COMPILE_START` | The user starts a compile | File names | `CompileMonitor` |
| `COMPILE_OK` | A compile succeeds | File names | `CompileMonitor` |
| `COMPILE_FAILED` | A compile finishes with errors | File names | `CompileMonitor` |
| `COMPILE_ERROR` | The compiler reports an error | `code\|line\|message`, for example `E02\|12\|';' expected` | `CompileMonitor` |
| `RUN` | A method or constructor is run | `Class.method \| status \| result` | `RunMonitor` |
| `EDIT` | The text in an open editor changed | Class name | `EditorMonitor` |
| `IDLE` | An open editor was unchanged for 2 minutes | Class name | `EditorMonitor` |

Only compiles started by the user are recorded, so BlueJ's own background compiles do not appear. Compile errors are turned into short codes (`E01` to `E18`, and `E99` for anything else) by `ErrorCodes`.

## Design patterns used

| Pattern | Classes | Page |
|---|---|---|
| Observer | `ClassMonitor`, `CompileMonitor`, `RunMonitor` and `TelemetryExtension` listening to BlueJ | [Observer Pattern](Observer-Pattern) |
| Facade | `TelemetryExtension` | [Facade Pattern](Facade-Pattern) |
| Strategy | `Exporter` with `JsonExporter` and `PdfExporter` | [Strategy Pattern](Strategy-Pattern) |
| Template Method | `AbstractExporter` | [Template Method Pattern](Template-Method-Pattern) |
| Command | `Command`, `ExportCommand`, `ExportRunner` | [Command Pattern](Command-Pattern) |

The Singleton pattern is not allowed in this project. `TelemetryExtension` creates the one `EventBuffer` itself and passes it to everything that needs it.
