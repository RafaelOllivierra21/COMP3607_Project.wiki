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

Types that belong to BlueJ or to Java itself (for example `Extension`, `MenuGenerator`, `Runnable`) are left out so the diagram only shows our own classes. To keep it readable, a few minor dependencies are also not drawn: `TelemetryExtension`, `TelemetryMenu` and `AutosaveTimer` each hold the list of `Exporter` objects, and `TelemetryExtension` also creates an `ExportCommand` for the final report when BlueJ closes.

#### What each part does

| Part | Classes | Responsibility |
|---|---|---|
| Entry point | `TelemetryExtension` | Creates and connects everything. See [Facade Pattern](#facade-pattern). |
| Collecting | `ClassMonitor`, `CompileMonitor`, `RunMonitor`, `EditorMonitor` | Turn what BlueJ reports into events. See [Observer Pattern](#observer-pattern). |
| Storing | `EventBuffer`, `TelemetryEvent` | Hold the recorded events. |
| Exporting | `Exporter`, `AbstractExporter`, `JsonExporter`, `PdfExporter` | Write the JSON and PDF files. See [Strategy Pattern](#strategy-pattern) and [Template Method Pattern](#template-method-pattern). |
| Running exports | `Command`, `ExportCommand`, `ExportRunner`, `AutosaveTimer`, `TelemetryMenu` | Run export jobs on a background thread. See [Command Pattern](#command-pattern). |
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

> **TODO (Rafael):** write this section in the same format as the Observer and Facade sections above: what the pattern is, where it is used (class names linked to the API Reference), a class diagram, an annotated code snippet, the benefits here, and how it follows SOLID. Classes: `Exporter`, `JsonExporter`, `PdfExporter`. Delete this note when done.


## Template Method pattern

> **TODO (Rafael):** write this section in the same format as the Observer and Facade sections above: what the pattern is, where it is used (class names linked to the API Reference), a class diagram, an annotated code snippet, the benefits here, and how it follows SOLID. Classes: `AbstractExporter`. Delete this note when done.


## Command pattern

> **TODO (Rafael):** write this section in the same format as the Observer and Facade sections above: what the pattern is, where it is used (class names linked to the API Reference), a class diagram, an annotated code snippet, the benefits here, and how it follows SOLID. Classes: `Command`, `ExportCommand`, `ExportRunner`. Delete this note when done.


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
