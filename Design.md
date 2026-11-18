# Design

How the plugin is built: the class diagrams, the five design patterns (Observer, Facade, Strategy, Template Method and Command) and how the design follows the SOLID principles. Class and method names link to the [API Reference](API-Reference).

## Class diagrams

### Whole system

![Class diagram of the whole system](images/overall-class-diagram.png)

The classes live in two Java packages. The telemetry collection classes are in `comp3607.telemetry`, and the report classes are in its sub-package `comp3607.telemetry.report`.

#### How to read it

| Symbol | Meaning |
|---|---|
| Solid line with a filled diamond | Composition: the class creates and owns the other (`TelemetryExtension` owns the `EventBuffer`) |
| Solid line with a hollow diamond | Aggregation: the class holds the other (`ExportRunner` holds a queue of `Command` objects) |
| Solid line with an open arrow | Association: the class keeps a reference to the other (each monitor keeps the `EventBuffer`) |
| Dotted line with an open arrow | Dependency: the class creates or uses the other (`TelemetryExtension` creates the monitors) |
| Dotted line with a hollow triangle | Implements an interface (`ExportCommand` implements `Command`) |
| Solid line with a hollow triangle | Extends a class (`JsonExporter` extends `AbstractExporter`) |

Types that belong to BlueJ or to Java itself (for example `Extension`, `MenuGenerator`, `Runnable`) are left out so the diagram only shows our own classes. To keep it readable, a few minor dependencies are also not drawn: `TelemetryExtension`, `TelemetryMenu` and `AutosaveTimer` each hold the list of `Exporter` objects, and `TelemetryExtension` also creates an `ExportCommand` for the final report when BlueJ closes. `TelemetryExtension`, `TelemetryMenu` and `AutosaveTimer` all use `ReportLocation` to find the folder the reports are saved in.

#### What each part does

| Part | Classes | Responsibility |
|---|---|---|
| Entry point | `TelemetryExtension` | Creates and connects everything. See [Facade Pattern](#facade-pattern). |
| Collecting | `ClassMonitor`, `CompileMonitor`, `RunMonitor`, `EditorMonitor` | Turn what BlueJ reports into events. See [Observer Pattern](#observer-pattern). |
| Storing | `EventBuffer`, `TelemetryEvent` | Hold the recorded events. |
| Exporting | `Exporter`, `AbstractExporter`, `JsonExporter`, `PdfExporter` | Write the JSON and PDF files. See [Strategy Pattern](#strategy-pattern) and [Template Method Pattern](#template-method-pattern). |
| Running exports | `Command`, `ExportCommand`, `ExportRunner`, `AutosaveTimer`, `TelemetryMenu` | Run export jobs on a background thread. See [Command Pattern](#command-pattern). |
| Saving | `ReportLocation` | Decides which folder the reports are saved in (the open project's folder) and what the files are called. |
| Summarising | `SessionAggregator`, `SessionSummary`, `DetailParser` | Work out totals from the events for the reports. |
| Error codes | `ErrorCodes` | Turn compiler messages into error codes. |

### Telemetry collection classes in detail

![Class diagram of the telemetry collection classes](images/part1-class-diagram.png)

`ClassMonitor` and `EditorMonitor` also implement `Runnable`, because each runs on its own thread every 5 seconds. `EditorState` is a small class nested inside `EditorMonitor`. Every field and method is described in [API Reference](API-Reference).

### Diagrams for each design pattern

| Pattern | Diagram |
|---|---|
| Observer | [Observer Pattern](#observer-pattern) |
| Facade | [Facade Pattern](#facade-pattern) |
| Strategy | [Strategy Pattern](#strategy-pattern) |
| Template Method | [Template Method Pattern](#template-method-pattern) |
| Command | [Command Pattern](#command-pattern) |

## Observer pattern

### What the pattern is

The Observer pattern lets many objects react when something happens in another object, without that object knowing who is listening. The object being watched is the **subject**. Each object that wants to hear about changes is an **observer**. Observers register with the subject once, and the subject calls them back whenever something happens.

### Where it is used

BlueJ already works this way for its extensions. It keeps lists of listeners and calls them when the user compiles, runs code, changes a class or opens a project. The plugin uses this by making each of its monitors an observer.

| Role | Class | Listener interface from BlueJ | What BlueJ tells it |
|---|---|---|---|
| Subject | `BlueJ` (library class) | | Keeps the listeners and calls them |
| Observer | [`CompileMonitor`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/CompileMonitor.java) | `CompileListener` | A compile started, succeeded, failed, or the compiler reported an error |
| Observer | [`RunMonitor`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/RunMonitor.java) | `InvocationFinishedListener` | A method or constructor finished running |
| Observer | [`ClassMonitor`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/ClassMonitor.java) | `ClassListener` | A class was renamed, removed, or finished compiling |
| Observer | [`TelemetryExtension`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/TelemetryExtension.java) | `PackageListener` | A project was opened or is closing |

[`EditorMonitor`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/EditorMonitor.java) is **not** an observer. BlueJ has no event for typing, so it checks the open editors every 5 seconds on its own thread instead.

### Class diagram

![Observer class diagram](images/observer-class-diagram.png)

The classes marked as external belong to the BlueJ Extensions API. The four monitors implement the listener interfaces and write what they hear into the shared [`EventBuffer`](API-Reference#eventbuffer).

### How it works

1. **Register.** When BlueJ loads the plugin it calls [`TelemetryExtension.startup()`](API-Reference#telemetryextensionstartup). That method creates each monitor and registers it with BlueJ.
2. **Notify.** When the user does something, BlueJ calls the matching method on every registered listener and passes an event object that describes what happened.
3. **Record.** The monitor reads the event object and adds one `TelemetryEvent` to the `EventBuffer`. It does nothing else. Writing files is done later by the report package.

### Code

#### Registering the observers

From [`TelemetryExtension.startup()`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/TelemetryExtension.java) (excerpt):

```java
bluej.addPackageListener(this);

ClassMonitor classMonitor = new ClassMonitor(bluej, buffer);
bluej.addClassListener(classMonitor);
// ... starts the class scanning thread ...

bluej.addCompileListener(new CompileMonitor(buffer));
bluej.addInvocationFinishedListener(new RunMonitor(buffer));
```

- Each `add...Listener` call registers one observer with the subject, `bluej`.
- `this` is registered as a `PackageListener`, so `TelemetryExtension` is itself an observer of project open and close.
- Every monitor receives the same `buffer`, so all their events end up in one place.
- Adding a new kind of monitor means adding one more registration line here.

#### Being notified: compile errors

From [`CompileMonitor.compileError()`](API-Reference#compilemonitorcompileerror). BlueJ calls this method when the compiler finds an error:

```java
@Override
public void compileError(CompileEvent event) {
    if (!event.isUserGeneratedCompilation()) {
        return;
    }
    String message = event.getErrorMessage();
    if (message == null) {
        message = "";
    }
    String code = ErrorCodes.codeFor(message);
    buffer.add(TelemetryEvent.COMPILE_ERROR,
            code + "|" + event.getErrorLineNumber() + "|" + message);
}
```

- `event` is the data BlueJ pushes to the observer: the message, the line number and whether the user started the compile.
- The first check ignores BlueJ's own background compiles, so only compiles the student asked for are recorded.
- [`ErrorCodes.codeFor()`](API-Reference#errorcodescodefor) turns the compiler message into a short code such as `E02`.
- The monitor only records the event. It does not decide what the report shows.

#### Being notified: runs

From [`RunMonitor.invocationFinished()`](API-Reference#runmonitorinvocationfinished). BlueJ calls this method each time a method or constructor finishes running:

```java
@Override
public void invocationFinished(InvocationFinishedEvent event) {
    String method = event.getMethodName();
    if (method == null) {
        method = "unknown";
    }

    String resultText = "";
    try {
        Object result = event.getResult();
        if (result != null && !(result instanceof BObject)) {
            resultText = result.toString();
        }
    } catch (RuntimeException e) {
        resultText = "";
    }

    buffer.add(TelemetryEvent.RUN,
            event.getClassName() + "." + method + " | " + status(event) + " | " + resultText);
}
```

- BlueJ does not always supply a method name (constructors, exceptions and terminated runs), so `unknown` is used instead.
- A result that is an object is left out, because BlueJ only gives a reference to it, not a readable value.
- `status(event)` turns how the run ended into `normal`, `exception` or `terminated`.

#### Being notified: class changes

From [`ClassMonitor.classRemoved()`](API-Reference#classmonitorclassremoved):

```java
@Override
public synchronized void classRemoved(ClassEvent event) {
    String name = event.getBClass().getName();
    buffer.add(TelemetryEvent.CLASS_DELETE, name);

    Set<String> known = knownClasses.get(projectName(event));
    if (known != null) {
        known.remove(name);
    }
}
```

- The method records the deleted class, then forgets it so the 5 second class scan does not get confused.
- `ClassMonitor` also implements [`classNameChanged()`](API-Reference#classmonitorclassnamechanged) and [`classStateChanged()`](API-Reference#classmonitorclassstatechanged), which records `METHOD_DEFINED` when a class compiles.

### Benefits of using the pattern here

- **No polling for events BlueJ already announces.** The monitors do no work until BlueJ calls them.
- **Loose coupling.** BlueJ does not know what the monitors do with the events, and the monitors do not know about each other or about the report.
- **Easy to extend.** A new kind of monitor is a new class plus one registration line in `startup()`. The existing monitors do not change.
- **Each monitor has a small job.** `CompileMonitor` only knows about compiles, `RunMonitor` only about runs.

### SOLID

| Principle | How this design follows it |
|---|---|
| **S**ingle Responsibility | Each monitor listens for one kind of event and only records it. Writing the files is left to the report package. |
| **O**pen/Closed | New events are handled by adding a monitor and registering it. The existing monitors are not edited. |
| **L**iskov Substitution | BlueJ only depends on the listener interfaces, so any class that implements one can be registered in place of another. |
| **I**nterface Segregation | Partly. `CompileListener` forces `CompileMonitor` to implement `compileWarning()`, which it leaves empty because warnings are not reported. The other listener interfaces are only implemented where they are needed. |
| **D**ependency Inversion | The monitors depend on BlueJ's listener interfaces, not on how BlueJ calls them. They only know the `EventBuffer`, not the exporters. `EventBuffer` is a concrete class, so this principle is only partly met. |

### Trade-offs

- **Limited by BlueJ.** Only events that BlueJ announces can be observed. New classes and typing are not announced, so `ClassMonitor` compares the class list every 5 seconds and `EditorMonitor` samples the editors every 5 seconds.
- **Several threads write at once.** BlueJ calls the listeners while the sampling threads also add events. The `synchronized` methods of [`EventBuffer`](API-Reference#eventbuffer) keep this safe.

## Facade pattern

### What the pattern is

The Facade pattern gives a group of classes one simple front door. Code that uses the group only talks to the facade, so it does not need to know which classes sit behind it or how they fit together.

### Where it is used

[`TelemetryExtension`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/TelemetryExtension.java) is the facade. It is the only class BlueJ loads. BlueJ calls a few methods on it ([`startup()`](API-Reference#telemetryextensionstartup), [`terminate()`](API-Reference#telemetryextensionterminate), [`getName()`](API-Reference#telemetryextensiongetname) and a few more) and never touches the classes behind it.

| Role | Classes |
|---|---|
| **Facade** | `TelemetryExtension` |
| **Client** | BlueJ, which loads the extension and calls `startup()` and `terminate()` |
| **Subsystem: collecting data** | `ClassMonitor`, `CompileMonitor`, `RunMonitor`, `EditorMonitor`, `EventBuffer`, `TelemetryEvent`, `ErrorCodes` |
| **Subsystem: reporting** | `JsonExporter`, `PdfExporter`, `ExportRunner`, `ExportCommand`, `AutosaveTimer`, `TelemetryMenu` |

### Class diagram

![Facade class diagram](images/facade-class-diagram.png)

BlueJ is the client and only has an arrow to `TelemetryExtension`. There is no arrow from BlueJ to the classes behind it.

### What the facade hides

Without a facade, BlueJ would have to create the four monitors, start the two sampling threads, create the shared buffer and the two exporters, start the thread that writes files, add the Tools menu item and start the autosave thread, and connect them in the right order. With the facade, BlueJ calls `startup()` once.

#### Starting up

From [`TelemetryExtension.startup()`](API-Reference#telemetryextensionstartup) (excerpt):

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

#### Shutting down

From [`TelemetryExtension.terminate()`](API-Reference#telemetryextensionterminate) (excerpt):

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

#### The small interface BlueJ sees

[`getName()`](API-Reference#telemetryextensiongetname), [`getVersion()`](API-Reference#telemetryextensiongetversion), [`getDescription()`](API-Reference#telemetryextensiongetdescription), [`getURL()`](API-Reference#telemetryextensiongeturl) and [`isCompatible()`](API-Reference#telemetryextensioniscompatible) are the only other methods BlueJ uses. They describe the plugin and check that BlueJ's extensions API is version 3 or newer.

### Benefits of using the pattern here

- **One entry point.** BlueJ depends on one class instead of about a dozen.
- **Hidden wiring.** The order of creating, connecting and starting the pieces is written once, in `startup()`.
- **Changes stay inside.** A new monitor or exporter is added in `startup()`. BlueJ's side does not change.
- **Clean shutdown.** All threads are stopped and the final report is written from one method.

### SOLID

| Principle | How this design follows it |
|---|---|
| **S**ingle Responsibility | Each class behind the facade has one job. The facade's job is to create them, connect them and give BlueJ one entry point. It also records project open and close, so it does a little more than a pure facade. |
| **O**pen/Closed | New monitors or exporters are added inside `startup()`. The classes BlueJ talks to do not change. |
| **L**iskov Substitution | `TelemetryExtension` extends BlueJ's `Extension` and can be used wherever BlueJ expects one. |
| **I**nterface Segregation | BlueJ only sees the small `Extension` interface, not the many classes behind it. |
| **D**ependency Inversion | The facade keeps the exporters in a `List<Exporter>`, the interface, not the concrete classes. It still creates `JsonExporter` and `PdfExporter` itself. |

### Trade-offs

- **A busy class.** `startup()` is long because it creates and connects everything. This is the price of having one place that knows how everything fits together.
- **No Singleton.** The project does not allow it, so the facade creates the one `EventBuffer` and passes it to the monitors and the report classes.

## Strategy pattern

### What the pattern is

The Strategy pattern puts each way of doing a job in its own class behind one shared interface. The code that needs the job done (the **context**) only talks to the interface, so the way it is done can be swapped without changing the context. Each class that does the job one way is a **concrete strategy**.

### Where it is used

The job here is "save a session's report to a file". There are two ways of doing it, JSON and PDF.

| Role | Class | What it does |
|---|---|---|
| **Strategy** | [`Exporter`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/Exporter.java) | The interface. One method, [`export()`](API-Reference#exporterexport), saves a report and returns the file |
| **Concrete strategy** | [`JsonExporter`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/JsonExporter.java) | Saves the session as a JSON file with Gson |
| **Concrete strategy** | [`PdfExporter`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/PdfExporter.java) | Saves the session as a PDF report with OpenPDF |
| **Context** | [`ExportCommand`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/ExportCommand.java) | Keeps a `List<Exporter>` and calls `export()` on each one without knowing which kind it is |
| **Client** | [`TelemetryExtension`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/TelemetryExtension.java) | Creates the strategies once in `startup()` and decides which ones each kind of export uses |

Both concrete strategies extend [`AbstractExporter`](API-Reference#abstractexporter), which is the [Template Method](#template-method-pattern) part of the design. The two patterns work together: Strategy decides **which** format is written, and Template Method decides **the order** every format is written in.

### Class diagram

```mermaid
classDiagram
    class Exporter {
        <<interface>>
        +export(summary, folder, name) File
    }
    class AbstractExporter {
        <<abstract>>
        +export(summary, folder, name) File
    }
    class JsonExporter
    class PdfExporter
    class ExportCommand {
        -exporters : List~Exporter~
        +execute()
    }
    class TelemetryExtension {
        +startup(bluej)
    }
    Exporter <|.. AbstractExporter : implements
    AbstractExporter <|-- JsonExporter : extends
    AbstractExporter <|-- PdfExporter : extends
    ExportCommand o-- "1..*" Exporter : runs each
    TelemetryExtension ..> JsonExporter : creates
    TelemetryExtension ..> PdfExporter : creates
```

`ExportCommand` only has an arrow to the `Exporter` interface. It has no arrow to `JsonExporter` or `PdfExporter`, which is the point of the pattern.

### How it works

1. **Create the strategies once.** `TelemetryExtension.startup()` makes one `JsonExporter` and one `PdfExporter`.
2. **Pick the strategies for each job.** A full report (the Tools menu snapshot and the final report) uses both. The autosave every 60 seconds only uses the JSON one, so it stays quick.
3. **Run them the same way.** When an export runs, `ExportCommand` loops over its list and calls `export()` on each one. It never checks which kind it has.

### Code

#### Choosing the strategies

From [`TelemetryExtension.startup()`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/TelemetryExtension.java) (excerpt):

```java
JsonExporter json = new JsonExporter();
PdfExporter pdf = new PdfExporter();

exporters = new ArrayList<>();
exporters.add(json);
exporters.add(pdf);

// autosave only needs the json
List<Exporter> autosaveExporters = new ArrayList<>();
autosaveExporters.add(json);
```

- This is the only place in the plugin that names the concrete classes.
- Both lists are typed as `List<Exporter>`, the interface, so everything after this point only sees the strategy.
- The autosave and the full report use the same context class with a different set of strategies. Nothing else had to change to make the autosave JSON only.

#### Using the strategies

From [`ExportCommand.execute()`](API-Reference#exportcommandexecute):

```java
SessionSummary summary = aggregator.summarise(buffer.getEvents(), System.currentTimeMillis());

for (Exporter exporter : exporters) {
    try {
        File file = exporter.export(summary, folder, name);
        System.out.println("[Telemetry] saved " + file.getPath());
    } catch (Exception e) {
        // one bad export shouldnt stop the others or crash the export thread
        System.out.println("[Telemetry] export failed: " + e);
    }
}
```

- The totals are worked out once by [`SessionAggregator`](API-Reference#sessionaggregator), then every strategy gets the same [`SessionSummary`](API-Reference#sessionsummary).
- The loop calls `export()` through the interface. There is no `if` or `instanceof` on the format.
- Each strategy is wrapped in its own `try`, so if the PDF fails the JSON is still saved.

### Benefits of using the pattern here

- **New formats without touching the export code.** A CSV or HTML report would be a new class that implements `Exporter` plus one line in `startup()`. `ExportCommand`, `ExportRunner` and the menu do not change.
- **Each format is self-contained.** Everything about Gson is in `JsonExporter` and everything about OpenPDF is in `PdfExporter`. A change to the PDF layout cannot break the JSON.
- **Different jobs, different strategies.** The autosave uses only JSON and the full report uses both, with the same context class.
- **Easy to test.** Each exporter is tested on its own with a fake summary and a temporary folder ([`JsonExporterTest`](Testing), [`PdfExporterTest`](Testing)), and `ExportCommandTest` checks that one failing exporter does not stop the others.

### SOLID

| Principle | How this design follows it |
|---|---|
| **S**ingle Responsibility | Each exporter has one job, writing one format. Working out the totals is done by `SessionAggregator`, not by the exporters. |
| **O**pen/Closed | New formats are added as new classes. `ExportCommand` is closed for modification. |
| **L**iskov Substitution | `JsonExporter` and `PdfExporter` can be used anywhere an `Exporter` is expected. Both create the folder if needed, replace an old file with the same name and return the file they wrote, as the `Exporter` JavaDoc says. |
| **I**nterface Segregation | `Exporter` has one method. A new format only has to provide what it actually needs. |
| **D**ependency Inversion | `ExportCommand` depends on the `Exporter` abstraction, and the concrete classes are only created in `startup()`. |

### Trade-offs

- **The client still names the concrete classes.** `TelemetryExtension` creates `JsonExporter` and `PdfExporter` itself. This is the one place that has to change when a format is added.
- **Every format gets the same summary.** If a future format needed data the summary does not have, `SessionSummary` and `SessionAggregator` would need a new field as well.

## Template Method pattern

### What the pattern is

The Template Method pattern fixes the order of the steps of a job in one method of a parent class (the **template method**), and lets subclasses fill in how each step is done. Steps every subclass must provide are **abstract**. Steps that are optional are **hooks**, which do nothing unless a subclass overrides them. The parent class calls the subclass, not the other way round. This is called the Hollywood principle: "don't call us, we'll call you".

### Where it is used

Every report is written in the same order: open the file, write the session details, write the compile details, write the optional parts, then save. Only how each part is written changes between JSON and PDF.

| Role | Class or method |
|---|---|
| **Abstract class** | [`AbstractExporter`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/AbstractExporter.java) |
| **Template method** | [`AbstractExporter.export()`](API-Reference#abstractexporterexport), which is `final` so no subclass can change the order |
| **Abstract steps** | [`getExtension()`](API-Reference#abstractexportergetextension), [`start()`](API-Reference#abstractexporterstart), [`writeSessionInfo()`](API-Reference#abstractexporterwritesessioninfo), [`writeCompileInfo()`](API-Reference#abstractexporterwritecompileinfo), [`finish()`](API-Reference#abstractexporterfinish) |
| **Hooks** | [`writeRunInfo()`](API-Reference#abstractexporterwriteruninfo), [`writeTimeline()`](API-Reference#abstractexporterwritetimeline), [`writeEvents()`](API-Reference#abstractexporterwriteevents) |
| **Concrete classes** | [`JsonExporter`](API-Reference#jsonexporter), [`PdfExporter`](API-Reference#pdfexporter) |

Which steps each subclass fills in:

| Step | Kind | `JsonExporter` | `PdfExporter` |
|---|---|---|---|
| `getExtension()` | abstract | `json` | `pdf` |
| `start(file)` | abstract | Starts an empty JSON object | Opens an A4 PDF and adds the title |
| `writeSessionInfo()` | abstract | `student_id`, `project_name`, times, active and idle time, edits | Header lines and the "Active vs idle time" table |
| `writeCompileInfo()` | abstract | Compile totals, `error_counts`, `compile_intervals` | "Errors by code" table and bar chart |
| `writeRunInfo()` | hook | `run_summary` | "Program runs" table |
| `writeTimeline()` | hook | not used | "Class and method timeline" table |
| `writeEvents()` | hook | `events`, every event in the session | not used |
| `finish()` | abstract | Writes the JSON text to the file | Closes the PDF |

### Class diagram

```mermaid
classDiagram
    class Exporter {
        <<interface>>
        +export(summary, folder, name) File
    }
    class AbstractExporter {
        <<abstract>>
        +export(summary, folder, name) File
        #getExtension() String*
        #start(file)*
        #writeSessionInfo(summary)*
        #writeCompileInfo(summary)*
        #finish()*
        #writeRunInfo(summary)
        #writeTimeline(summary)
        #writeEvents(summary)
    }
    class JsonExporter {
        -file : File
        -root : JsonObject
        #getExtension() String
        #start(file)
        #writeSessionInfo(summary)
        #writeCompileInfo(summary)
        #writeRunInfo(summary)
        #writeEvents(summary)
        #finish()
    }
    class PdfExporter {
        -document : Document
        -writer : PdfWriter
        #getExtension() String
        #start(file)
        #writeSessionInfo(summary)
        #writeCompileInfo(summary)
        #writeRunInfo(summary)
        #writeTimeline(summary)
        #finish()
    }
    Exporter <|.. AbstractExporter : implements
    AbstractExporter <|-- JsonExporter : extends
    AbstractExporter <|-- PdfExporter : extends
```

Methods marked `*` are abstract. `#` means protected, so only the class and its subclasses can call the steps. `export()` is `final` in the code. Each subclass only lists the steps it overrides, so the hooks it leaves out (`writeTimeline()` in `JsonExporter`, `writeEvents()` in `PdfExporter`) use the empty version from `AbstractExporter`.

### How it works

1. `ExportCommand` calls `export()` on an exporter.
2. `export()` makes the folder and works out the file name from `getExtension()`.
3. It then calls each step in the fixed order. Each call goes to the subclass's version if it has one, or to the empty hook in `AbstractExporter` if not.
4. `finish()` is always last, so the file is complete when `export()` returns it.

### Code

From [`AbstractExporter.export()`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/AbstractExporter.java):

```java
@Override
public final File export(SessionSummary summary, File folder, String name) throws IOException {
    folder.mkdirs();
    File file = new File(folder, name + "." + getExtension());

    start(file);
    writeSessionInfo(summary);
    writeCompileInfo(summary);
    writeRunInfo(summary);
    writeTimeline(summary);
    writeEvents(summary);
    finish();

    return file;
}

// hooks, they do nothing unless a subclass needs that part
protected void writeRunInfo(SessionSummary summary) throws IOException {
}
```

- `final` means no subclass can reorder, skip or add steps. The order lives in one place.
- The subclasses never call `export()`'s steps themselves. The parent calls them (Hollywood principle).
- The hooks have empty bodies, so `JsonExporter` does not need an empty `writeTimeline()` and `PdfExporter` does not need an empty `writeEvents()`.

A hook being filled in, from [`PdfExporter.writeRunInfo()`](API-Reference#pdfexporterwriteruninfo) (excerpt):

```java
@Override
protected void writeRunInfo(SessionSummary summary) throws IOException {
    add(heading("Program runs"));

    if (summary.getTotalRuns() == 0) {
        add(new Paragraph("No methods or constructors were run this session.", TEXT_FONT));
        return;
    }
    // ... one header row and one row of counts ...
}
```

- The "Program runs" section was added to the PDF late in the project by overriding this one hook. `AbstractExporter` and `JsonExporter` did not change. This is the Open/Closed principle in practice.

### Benefits of using the pattern here

- **The order is written once.** Without the template method, both exporters would repeat the same seven calls in the same order, and the two copies could drift apart.
- **Both reports always have the same structure.** Session details come first, then compiles, then runs, so the JSON and PDF describe the session in the same order.
- **Optional parts stay optional.** Hooks let each format skip parts that do not suit it without writing empty methods.
- **Safe to extend.** A new section is a new hook in `AbstractExporter` plus an override in the formats that need it. The worst case PDF is checked by `PdfExporterPageLimitTest`, so a new section that pushes the report past 2 pages is caught straight away.

### SOLID

| Principle | How this design follows it |
|---|---|
| **S**ingle Responsibility | `AbstractExporter` only decides the order. Each subclass only decides how its format writes each part. |
| **O**pen/Closed | New sections and new formats are added by overriding steps. `export()` is `final` and never edited for a new format. |
| **L**iskov Substitution | Both subclasses keep the contract of each step, for example `finish()` leaves a complete file, so either one works wherever an `AbstractExporter` or `Exporter` is used. |
| **I**nterface Segregation | Subclasses only override the hooks they need. Nothing forces `JsonExporter` to have a timeline or `PdfExporter` to list every event. |
| **D**ependency Inversion | The template method depends on its own abstract steps, not on JSON or PDF code. |

### Trade-offs

- **The order is the same for every format.** A format that needed a different order would not fit this design without changing `export()`.
- **The exporters keep state between steps.** `JsonExporter` keeps its JSON object and `PdfExporter` keeps its open document from `start()` to `finish()`, so one exporter must not run two exports at the same time. This is safe because every export runs on the one [`ExportRunner`](#command-pattern) thread.

## Command pattern

### What the pattern is

The Command pattern turns a request into an object. The object that wants something done (the **client**) creates a **command** and hands it to an **invoker**, which decides when to run it by calling `execute()`. The command knows which objects actually do the work (the **receivers**). The client does not have to wait for the work or know how it is done.

### Where it is used

Saving a report can take a moment, especially the PDF. If it ran on BlueJ's window thread, BlueJ would freeze while the file was written. So each export is turned into a command and run on a separate background thread.

| Role | Class | What it does |
|---|---|---|
| **Command** | [`Command`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/Command.java) | Interface with one method, [`execute()`](API-Reference#commandexecute) |
| **Concrete command** | [`ExportCommand`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/ExportCommand.java) | One export job: copy the events, work out the totals, write each file |
| **Invoker** | [`ExportRunner`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/ExportRunner.java) | Keeps a queue of commands and runs them one at a time on its own thread |
| **Client** | [`TelemetryMenu`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/TelemetryMenu.java) | Creates a snapshot command when the Tools menu item is clicked |
| **Client** | [`AutosaveTimer`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/AutosaveTimer.java) | Creates an autosave command every 60 seconds |
| **Client** | [`TelemetryExtension.terminate()`](API-Reference#telemetryextensionterminate) | Creates the final report command when BlueJ closes |
| **Receivers** | [`EventBuffer`](API-Reference#eventbuffer), [`SessionAggregator`](API-Reference#sessionaggregator) and the [exporters](#strategy-pattern) | Give the events, work out the totals and write the files |

Every client gets the folder and file name for its command from [`ReportLocation`](API-Reference#reportlocation), so all reports go into the open project's folder and are named after the project.

### Class diagram

```mermaid
classDiagram
    class Command {
        <<interface>>
        +execute()
    }
    class ExportCommand {
        -buffer : EventBuffer
        -exporters : List~Exporter~
        -folder : File
        -name : String
        +execute()
    }
    class ExportRunner {
        -queue : LinkedBlockingQueue~Command~
        +start()
        +submit(command)
        +run()
        +finish(lastCommand, maxWaitMillis)
    }
    class TelemetryMenu {
        +handle(event)
    }
    class AutosaveTimer {
        +run()
    }
    class TelemetryExtension {
        +terminate()
    }
    class EventBuffer
    class Exporter {
        <<interface>>
    }
    Command <|.. ExportCommand : implements
    ExportRunner o-- "0..*" Command : queue
    TelemetryMenu ..> ExportCommand : creates
    AutosaveTimer ..> ExportCommand : creates
    TelemetryExtension ..> ExportCommand : creates
    TelemetryMenu --> ExportRunner : submit()
    AutosaveTimer --> ExportRunner : submit()
    TelemetryExtension --> ExportRunner : finish()
    ExportCommand --> EventBuffer : reads
    ExportCommand --> Exporter : runs
```

`ExportRunner` only knows the `Command` interface. It never sees `ExportCommand`, the buffer or the exporters.

### How it works

1. **Start.** `TelemetryExtension.startup()` creates one `ExportRunner` and calls `start()`, which starts the `telemetry-export` thread.
2. **Create and hand over.** A client makes an `ExportCommand` with the buffer, the exporters, the folder and the name, then calls `submit()`. `submit()` only adds it to the queue and returns straight away, so BlueJ's window never waits.
3. **Run in order.** The export thread takes commands off the queue one at a time and calls `execute()`. Because there is one thread, two reports are never written at the same time.
4. **Finish on close.** When BlueJ closes, `terminate()` calls `finish()` with the final report command. The runner runs anything still waiting, then the final report, and BlueJ waits up to 10 seconds for it.

### Code

#### Creating and handing over a command

From [`TelemetryMenu.handle()`](API-Reference#telemetrymenuhandle), which runs on BlueJ's window thread when the menu item is clicked:

```java
File folder = location.getFolder();
String name = location.nameWithTime("snapshot");
runner.submit(new ExportCommand(buffer, exporters, folder, name));

// show() instead of showAndWait() so the bluej window doesnt get blocked
Alert alert = new Alert(Alert.AlertType.INFORMATION);
alert.setHeaderText("Telemetry report export started");
alert.setContentText("Saving " + name + ".json and .pdf to:\n" + folder.getPath());
alert.show();
```

- The menu is the client. It builds the request as an object and hands it to the invoker with `submit()`.
- It does not wait for the files. The message appears straight away while the export thread does the work.

#### The invoker running commands

From [`ExportRunner.run()`](API-Reference#exportrunnerrun):

```java
while (!stopping || !queue.isEmpty()) {
    try {
        // waits up to 1 second for a command so it can notice when stopping gets set
        Command command = queue.poll(1, TimeUnit.SECONDS);
        if (command != null) {
            command.execute();
        }
    } catch (InterruptedException e) {
        return;
    }
}
```

- The runner only calls `execute()` through the `Command` interface.
- The queue keeps commands in the order they were submitted. A snapshot clicked just before closing is still written before the final report.
- The loop keeps going until `finish()` sets `stopping` and the queue is empty, so no waiting command is lost.

#### The final report

From [`TelemetryExtension.terminate()`](API-Reference#telemetryextensionterminate) (excerpt):

```java
File folder = location.getFolder();
String name = location.nameWithTime("final");
runner.finish(new ExportCommand(buffer, exporters, folder, name), FINAL_REPORT_WAIT_MS);
```

- The same command class is used for the third client. Only the name changes.
- `finish()` waits at most `FINAL_REPORT_WAIT_MS` (10 seconds), so a stuck export can never stop BlueJ from closing.

### Benefits of using the pattern here

- **BlueJ never freezes.** Clicking the menu item only queues an object. The slow PDF writing happens on the export thread.
- **One export at a time.** All three clients go through the same queue, so the autosave and a snapshot can never write files at the same moment. This is also why the exporters do not have to be thread safe.
- **One command class for three requests.** The snapshot, the autosave and the final report are all `ExportCommand` objects with a different exporter list, folder and name.
- **The final report is written before BlueJ shuts down.** The queue and `finish()` make sure waiting jobs run first, with a time limit as a safety net.
- **Easy to test without BlueJ.** `ExportRunnerTest` submits simple commands and checks they run in order and that `finish()` stops the thread. `ExportCommandTest` checks the files are written and that one failing exporter does not stop the others.

### SOLID

| Principle | How this design follows it |
|---|---|
| **S**ingle Responsibility | `ExportCommand` does one export. `ExportRunner` only decides when commands run. The clients only decide when an export is needed. |
| **O**pen/Closed | A new kind of background job is a new class that implements `Command`. `ExportRunner` does not change. |
| **L**iskov Substitution | Any `Command` can be submitted to the runner, which only relies on `execute()`. |
| **I**nterface Segregation | `Command` has one method, which is all the runner needs. |
| **D**ependency Inversion | `ExportRunner` depends on the `Command` interface, and `ExportCommand` depends on the `Exporter` interface. Partly met: `ExportCommand` creates its own `SessionAggregator` instead of having one passed in. |

### Trade-offs

- **Exports wait their turn.** With one thread, a snapshot clicked during an autosave is written after it. Each export takes well under a second, so this is not noticeable.
- **A forced shutdown can skip the final report.** If BlueJ is killed instead of closed, `terminate()` never runs. The autosave every 60 seconds is the backup for this.
- **No undo.** The pattern can support undo, but exports only add files, so there is nothing to undo and the commands do not have an `undo()` method.
## SOLID principles

How the design of the plugin follows each of the five SOLID principles. The design pattern pages ([Observer](#observer-pattern), [Facade](#facade-pattern), [Strategy](#strategy-pattern), [Template Method](#template-method-pattern) and [Command](#command-pattern)) have more detail for their own classes.

### S: Single Responsibility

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

### O: Open/Closed

Code should be open for extension and closed for modification.

- A new kind of event is handled by adding a new monitor and one registration line in `TelemetryExtension.startup()`. The existing monitors are not edited.
- A new report format is a new class that extends `AbstractExporter` and is added to the exporter list. The classes that run exports, `ExportCommand` and `ExportRunner`, do not change.
- A new compile error code is one new row in the table in `ErrorCodes`. This is a change to data, not to the lookup logic.

### L: Liskov Substitution

Subclasses must work wherever their parent type is expected.

- Any class that implements one of BlueJ's listener interfaces can be registered in place of another. `CompileMonitor`, `RunMonitor` and `ClassMonitor` are used this way.
- `JsonExporter` and `PdfExporter` can be used anywhere an `Exporter` is expected. `ExportCommand` runs every exporter in its list the same way.
- `TelemetryExtension` can be used wherever BlueJ expects an `Extension`.

### I: Interface Segregation

Classes should not be forced to depend on methods they do not use.

- `Exporter` has one method, `export`. `Command` has one method, `execute`.
- `CompileListener` is BlueJ's interface, and it forces `CompileMonitor` to implement `compileWarning()`, which it leaves empty because warnings are not reported. This is the one place where the principle is not fully met, and it is caused by the BlueJ API, not by our design.

### D: Dependency Inversion

High level code should depend on abstractions, not on concrete classes.

- The monitors depend on BlueJ's listener interfaces, not on how BlueJ calls them.
- `ExportCommand` and `TelemetryExtension` keep their exporters as a `List<Exporter>`, the interface.
- `ExportRunner` holds `Command` objects, the interface, so it can run any kind of job.
- Not fully met: the monitors depend on the concrete class `EventBuffer`, and `TelemetryExtension` creates `JsonExporter` and `PdfExporter` itself.
