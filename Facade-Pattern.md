# Facade Pattern

## What the pattern is

The Facade pattern gives a group of classes one simple front door. Code that uses the group only talks to the facade, so it does not need to know which classes sit behind it or how they fit together.

## Where it is used

[`TelemetryExtension`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/TelemetryExtension.java) is the facade. It is the only class BlueJ loads. BlueJ calls a few methods on it ([`startup()`](API-Reference-Part-1#telemetryextensionstartup), [`terminate()`](API-Reference-Part-1#telemetryextensionterminate), [`getName()`](API-Reference-Part-1#telemetryextensiongetname) and a few more) and never touches the classes behind it.

| Role | Classes |
|---|---|
| **Facade** | `TelemetryExtension` |
| **Client** | BlueJ, which loads the extension and calls `startup()` and `terminate()` |
| **Subsystem: collecting data** | `ClassMonitor`, `CompileMonitor`, `RunMonitor`, `EditorMonitor`, `EventBuffer`, `TelemetryEvent`, `ErrorCodes` |
| **Subsystem: reporting** | `JsonExporter`, `PdfExporter`, `ExportRunner`, `ExportCommand`, `AutosaveTimer`, `TelemetryMenu` |

## Class diagram

![Facade class diagram](images/facade-class-diagram.png)

BlueJ is the client and only has an arrow to `TelemetryExtension`. There is no arrow from BlueJ to the classes behind it.

## What the facade hides

Without a facade, BlueJ would have to create the four monitors, start the two sampling threads, create the shared buffer and the two exporters, start the thread that writes files, add the Tools menu item and start the autosave thread, and connect them in the right order. With the facade, BlueJ calls `startup()` once.

### Starting up

From [`TelemetryExtension.startup()`](API-Reference-Part-1#telemetryextensionstartup) (excerpt):

```java
@Override
public void startup(BlueJ bluej) {
    bluej.addPackageListener(this);

    ClassMonitor classMonitor = new ClassMonitor(bluej, buffer);
    bluej.addClassListener(classMonitor);
    classSampler = new Thread(classMonitor, "telemetry-class-sampler");
    classSampler.setDaemon(true);
    classSampler.start();

    bluej.addCompileListener(new CompileMonitor(buffer));
    bluej.addInvocationFinishedListener(new RunMonitor(buffer));

    EditorMonitor editorMonitor = new EditorMonitor(bluej, buffer);
    editorSampler = new Thread(editorMonitor, "telemetry-editor-sampler");
    editorSampler.setDaemon(true);
    editorSampler.start();

    // ... then the exporters, the writer thread, the Tools menu and the autosave thread
}
```

- The monitors are created and connected to BlueJ and to the shared `buffer` in one place.
- The two sampling threads are started here and kept in fields so they can be stopped later.
- The rest of the method does the same for the report side: it creates the exporters, starts the writer thread, adds the Tools menu item and starts the autosave thread.

### Shutting down

From [`TelemetryExtension.terminate()`](API-Reference-Part-1#telemetryextensionterminate) (excerpt):

```java
@Override
public void terminate() {
    if (classSampler != null) {
        classSampler.interrupt();
    }
    if (editorSampler != null) {
        editorSampler.interrupt();
    }

    // ... stops autosave and writes the final report before BlueJ closes
}
```

- BlueJ calls this once when it closes. The facade stops everything it started and writes the final report. BlueJ does not need to know any of those steps.

### The small interface BlueJ sees

[`getName()`](API-Reference-Part-1#telemetryextensiongetname), [`getVersion()`](API-Reference-Part-1#telemetryextensiongetversion), [`getDescription()`](API-Reference-Part-1#telemetryextensiongetdescription), [`getURL()`](API-Reference-Part-1#telemetryextensiongeturl) and [`isCompatible()`](API-Reference-Part-1#telemetryextensioniscompatible) are the only other methods BlueJ uses. They describe the plugin and check that BlueJ's extensions API is version 3 or newer.

## Benefits of using the pattern here

- **One entry point.** BlueJ depends on one class instead of about a dozen.
- **Hidden wiring.** The order of creating, connecting and starting the pieces is written once, in `startup()`.
- **Changes stay inside.** A new monitor or exporter is added in `startup()`. BlueJ's side does not change.
- **Clean shutdown.** All threads are stopped and the final report is written from one method.

## SOLID

| Principle | How this design follows it |
|---|---|
| **S**ingle Responsibility | Each class behind the facade has one job. The facade's job is to create them, connect them and give BlueJ one entry point. It also records project open and close, so it does a little more than a pure facade. |
| **O**pen/Closed | New monitors or exporters are added inside `startup()`. The classes BlueJ talks to do not change. |
| **L**iskov Substitution | `TelemetryExtension` extends BlueJ's `Extension` and can be used wherever BlueJ expects one. |
| **I**nterface Segregation | BlueJ only sees the small `Extension` interface, not the many classes behind it. |
| **D**ependency Inversion | The facade keeps the exporters in a `List<Exporter>`, the interface, not the concrete classes. It still creates `JsonExporter` and `PdfExporter` itself. |

## Trade-offs

- **A busy class.** `startup()` is long because it creates and connects everything. This is the price of having one place that knows how everything fits together.
- **No Singleton.** The project does not allow it, so the facade creates the one `EventBuffer` and passes it to the monitors and the report classes.
