# API Reference: Part 1 (telemetry collection)

This page lists every class, field and method in the telemetry collection part of the plugin. The text comes straight from the JavaDoc comments in the source files, so the two always agree. Each class heading links to its source file.

The report package (exporters, menu, autosave) is documented separately.

| Class | Role |
|---|---|
| [`TelemetryExtension`](#telemetryextension) | Plugin entry point (Facade, and Observer of project open/close) |
| [`ClassMonitor`](#classmonitor) | Observer of class changes, plus a 5 second class list scan |
| [`CompileMonitor`](#compilemonitor) | Observer of compiles |
| [`RunMonitor`](#runmonitor) | Observer of method and constructor runs |
| [`EditorMonitor`](#editormonitor) | 5 second editor sampler (edit and idle) |
| [`EventBuffer`](#eventbuffer) | Thread-safe event store |
| [`TelemetryEvent`](#telemetryevent) | One recorded event, plus the event type constants |
| [`ErrorCodes`](#errorcodes) | Compiler message to error code lookup |

## TelemetryExtension

Source: [TelemetryExtension.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/TelemetryExtension.java)

Serves as the entry point of the BlueJ telemetry plugin and as the Facade for the whole system.

BlueJ creates the one instance itself, so other classes should not. BlueJ loads this class and calls `startup()`, which creates and wires up the monitors, the shared `EventBuffer`, the exporters, the Tools menu and the autosave thread. Everything else only has to talk to this one class. When BlueJ closes, `terminate()` stops the threads and writes the final report.

It is also an Observer of BlueJ's `PackageListener`, which it uses to record when projects are opened and closed.


### Fields

| Field | Description |
|---|---|
| `private static final long FINAL_REPORT_WAIT_MS` | How long BlueJ waits for the final report to be written when it closes, in milliseconds. |
| `private final EventBuffer buffer` | Shared buffer that every monitor records into and the exporters read from. |
| `private Thread classSampler` | Background thread running the `ClassMonitor` scan. |
| `private Thread editorSampler` | Background thread running the `EditorMonitor` sampling. |
| `private File folder` | Folder the JSON and PDF reports are saved in. |
| `private List<Exporter> exporters` | The exporters used for a full report: JSON and PDF. |
| `private ExportRunner runner` | The single background thread that writes every report file. |
| `private Thread autosaver` | Background thread that saves the JSON report every 60 seconds in case BlueJ crashes. |

### Constructor and methods

#### TelemetryExtension.TelemetryExtension

`public TelemetryExtension()`

Creates the extension. BlueJ calls this once when it loads the plugin. The constructor does nothing else, because all the setup happens in `startup()`.

#### TelemetryExtension.getBuffer

`public EventBuffer getBuffer()`

Returns the shared buffer, for any class that needs to read or add events.

**Returns:** the one buffer shared by all the monitors and the exporters

#### TelemetryExtension.startup

`public void startup(BlueJ bluej)`

Registers the listeners, starts the background threads, and sets up the Tools menu and autosave. BlueJ calls this once when the plugin loads.

**Parameters**

- `bluej`: the BlueJ entry point

#### TelemetryExtension.packageOpened

`public void packageOpened(PackageEvent event)`

Records `TelemetryEvent.PROJECT_OPEN` with the project name.

**Parameters**

- `event`: the package event from BlueJ

#### TelemetryExtension.packageClosing

`public void packageClosing(PackageEvent event)`

Records `TelemetryEvent.PROJECT_CLOSE` with the project name, or `unknown` if the project can no longer be read.

**Parameters**

- `event`: the package event from BlueJ

#### TelemetryExtension.terminate

`public void terminate()`

Stops the background threads and writes the final report. BlueJ calls this once when it closes.

#### TelemetryExtension.isCompatible

`public boolean isCompatible()`

Returns whether this plugin can run with the BlueJ that loaded it. The plugin needs version 3 or newer of BlueJ's extensions API.

**Returns:** `true` if the plugin can run, `false` if BlueJ is too old

#### TelemetryExtension.getName

`public String getName()`

Returns the name BlueJ lists for this plugin.

**Returns:** the plugin name, `BlueJ Telemetry`

#### TelemetryExtension.getVersion

`public String getVersion()`

Returns the version number BlueJ shows next to the plugin name.

**Returns:** the version text

#### TelemetryExtension.getDescription

`public String getDescription()`

Returns the one line description BlueJ shows for this plugin.

**Returns:** the description text

#### TelemetryExtension.getURL

`public URL getURL()`

Returns the web page BlueJ links to from the plugin's information, which is the project's GitHub page.

**Returns:** the GitHub page address, or `null` if the address cannot be built

## ClassMonitor

Source: [ClassMonitor.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/ClassMonitor.java)

Watches the classes in the open projects and records what happens to them. It does two jobs:

- As an Observer of BlueJ's `ClassListener`, it is called back when a class is renamed, removed, or finishes compiling (which records its methods).
- As a `Runnable` on its own thread, it compares the class list every five seconds to spot newly created classes, because BlueJ gives no callback for that.
Everything is recorded into the `EventBuffer`. `TelemetryExtension.startup()` creates one monitor, registers it with BlueJ and starts its thread.


### Fields

| Field | Description |
|---|---|
| `private static final long INTERVAL_MS` | How long to wait between class list scans, in milliseconds. |
| `private final BlueJ bluej` | Entry point to BlueJ, used to list the open projects and their classes. |
| `private final EventBuffer buffer` | Shared buffer the class events are written into. |
| `private final Map<String, Set<String>> knownClasses` | Class names seen at the last scan, keyed by project name. |

### Constructor and methods

#### ClassMonitor.ClassMonitor

`public ClassMonitor(BlueJ bluej, EventBuffer buffer)`

Creates the monitor. It does not start scanning until `run()` is started on a thread.

**Parameters**

- `bluej`: the BlueJ entry point
- `buffer`: the shared buffer to record class events into

#### ClassMonitor.run

`public void run()`

Scans the class list every `INTERVAL_MS` milliseconds until the thread is interrupted.

#### ClassMonitor.scan

`private synchronized void scan()`

Compares the classes now with the classes at the last scan and records `TelemetryEvent.CLASS_CREATE` for each new one. A project seen for the first time is only remembered, so its existing classes are not reported as new.

#### ClassMonitor.classNameChanged

`public synchronized void classNameChanged(ClassEvent event)`

Records `TelemetryEvent.CLASS_RENAME` as `OldName -> NewName` and updates the remembered class names so the next scan does not report it as a new class.

**Parameters**

- `event`: the class event from BlueJ

#### ClassMonitor.classRemoved

`public synchronized void classRemoved(ClassEvent event)`

Records `TelemetryEvent.CLASS_DELETE` and forgets the class.

**Parameters**

- `event`: the class event from BlueJ

#### ClassMonitor.classStateChanged

`public void classStateChanged(ClassEvent event)`

When a class has just compiled successfully, records `TelemetryEvent.METHOD_DEFINED` as `ClassName.methodName` for each method declared in it. The same method is recorded again after every successful compile, so the report removes the repeats.

**Parameters**

- `event`: the class event from BlueJ

#### ClassMonitor.projectName

`private String projectName(ClassEvent event)`

Finds the name of the project a class event belongs to.

**Parameters**

- `event`: the class event from BlueJ

**Returns:** the project name, or `null` if the project is no longer open

## CompileMonitor

Source: [CompileMonitor.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/CompileMonitor.java)

Listens to BlueJ's compiler as an Observer. BlueJ is the subject and calls this class back whenever a compile starts, succeeds, fails or reports an error.

Only compiles the user asked for are recorded, so BlueJ's own background compiles do not show up in the report. Events go into the `EventBuffer`. `TelemetryExtension` creates the monitor and registers it with BlueJ when the plugin starts.


### Fields

| Field | Description |
|---|---|
| `private final EventBuffer buffer` | Shared buffer the compile events are written into. |

### Constructor and methods

#### CompileMonitor.CompileMonitor

`public CompileMonitor(EventBuffer buffer)`

Creates the monitor.

**Parameters**

- `buffer`: the shared buffer to record compile events into

#### CompileMonitor.compileStarted

`public void compileStarted(CompileEvent event)`

Records `TelemetryEvent.COMPILE_START` with the names of the files being compiled.

**Parameters**

- `event`: the compile event from BlueJ

#### CompileMonitor.compileWarning

`public void compileWarning(CompileEvent event)`

Ignores compiler warnings. BlueJ requires this method, but warnings are not part of the report, so nothing is recorded.

**Parameters**

- `event`: the compile event from BlueJ

#### CompileMonitor.compileError

`public void compileError(CompileEvent event)`

Records `TelemetryEvent.COMPILE_ERROR` as `code|line|message`, using `ErrorCodes.codeFor()` to work out the short error code.

**Parameters**

- `event`: the compile event from BlueJ, holding the error message and line number

#### CompileMonitor.compileSucceeded

`public void compileSucceeded(CompileEvent event)`

Records `TelemetryEvent.COMPILE_OK` with the names of the files that compiled.

**Parameters**

- `event`: the compile event from BlueJ

#### CompileMonitor.compileFailed

`public void compileFailed(CompileEvent event)`

Records `TelemetryEvent.COMPILE_FAILED` with the names of the files that did not compile.

**Parameters**

- `event`: the compile event from BlueJ

#### CompileMonitor.fileNames

`private String fileNames(CompileEvent event)`

Joins the names of the files in a compile into one comma separated string.

**Parameters**

- `event`: the compile event from BlueJ

**Returns:** the file names such as `Hello.java,Main.java`

## RunMonitor

Source: [RunMonitor.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/RunMonitor.java)

Listens for finished method and constructor runs as an Observer of BlueJ. BlueJ is the subject and calls this class back each time something finishes running, for example when the user calls a method on the object bench.

Each run is recorded into the `EventBuffer` as `Class.method | status | result`. `TelemetryExtension` creates the monitor and registers it with BlueJ when the plugin starts.


### Fields

| Field | Description |
|---|---|
| `private final EventBuffer buffer` | Shared buffer the run events are written into. |

### Constructor and methods

#### RunMonitor.RunMonitor

`public RunMonitor(EventBuffer buffer)`

Creates the monitor.

**Parameters**

- `buffer`: the shared buffer to record run events into

#### RunMonitor.invocationFinished

`public void invocationFinished(InvocationFinishedEvent event)`

Records `TelemetryEvent.RUN` when a run finishes. If BlueJ does not give a method name (constructors, exceptions, terminated runs) `unknown` is used. Object results are left out because BlueJ only gives a reference to them.

**Parameters**

- `event`: the invocation event from BlueJ

#### RunMonitor.status

`private String status(InvocationFinishedEvent event)`

Turns how the run ended into a short word for the report.

**Parameters**

- `event`: the invocation event from BlueJ

**Returns:** `normal`, `exception`, `terminated` or `unknown`

## EditorMonitor

Source: [EditorMonitor.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/EditorMonitor.java)

Samples the open code editors every five seconds to record editing and idle time.

BlueJ gives no callback when the user types, so this class polls instead of being an Observer. It remembers a hash of each open editor's text: a changed hash means `TelemetryEvent.EDIT`, and an unchanged one for two minutes means `TelemetryEvent.IDLE`. Idle is reported once per quiet period for each class. `TelemetryExtension` starts the monitor on its own background thread when the plugin starts.


### Fields

| Field | Description |
|---|---|
| `private static final long INTERVAL_MS` | How long to wait between samples, in milliseconds. |
| `private static final long IDLE_MS` | How long an editor must stay unchanged to count as idle, in milliseconds (two minutes). |
| `EditorState.lastHash (int)` | Hash of the editor text at the last sample. |
| `EditorState.lastChange (long)` | Time the text last changed, in milliseconds since the epoch. |
| `EditorState.idleReported (boolean)` | Whether `TelemetryEvent.IDLE` has already been recorded for this quiet period. |
| `private final BlueJ bluej` | Entry point to BlueJ, used to list the open projects and their classes. |
| `private final EventBuffer buffer` | Shared buffer the edit and idle events are written into. |
| `private final Map<String, EditorState> states` | State of each open editor, keyed by `projectName:ClassName`. |

### Nested class

`private static class EditorState`: What is remembered about one open editor between samples.

### Constructor and methods

#### EditorMonitor.EditorMonitor

`public EditorMonitor(BlueJ bluej, EventBuffer buffer)`

Creates the monitor. It does not start sampling until `run()` is started on a thread.

**Parameters**

- `bluej`: the BlueJ entry point
- `buffer`: the shared buffer to record edit and idle events into

#### EditorMonitor.run

`public void run()`

Samples the editors every `INTERVAL_MS` milliseconds until the thread is interrupted.

#### EditorMonitor.sample

`private void sample()`

Looks at every class in every open project once, then forgets editors that have been closed.

#### EditorMonitor.sampleClass

`private void sampleClass(String projectName, BClass bclass, Set<String> openEditors, long now)`

Checks one class. Classes without an open editor are skipped.

**Parameters**

- `projectName`: name of the project the class belongs to
- `bclass`: the class to check
- `openEditors`: collects the keys of the editors found open in this sample
- `now`: the time of this sample, in milliseconds since the epoch

#### EditorMonitor.readText

`private String readText(JavaEditor editor)`

Reads the full text of an editor.

**Parameters**

- `editor`: the open Java editor

**Returns:** the whole source text, or an empty string if none could be read

#### EditorMonitor.check

`private void check(String key, String className, int hash, long now)`

Compares an editor's text with the last sample and records an edit or idle event. The first sample of an editor only remembers it, so opening a file is not an edit.

**Parameters**

- `key`: the `projectName:ClassName` key for this editor
- `className`: the class name, used as the event detail
- `hash`: hash of the editor text right now
- `now`: the time of this sample, in milliseconds since the epoch

## EventBuffer

Source: [EventBuffer.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/EventBuffer.java)

Stores the `TelemetryEvent`s recorded during a session and keeps them safe to use from several threads at once.

Every monitor (class, compile, run, editor) adds events from its own thread, while the report package reads them from another. Both methods are synchronized, so no event is lost or half written. The monitors only record into this buffer and never write files themselves.

`TelemetryExtension` creates the one shared buffer and passes it to every monitor and to the exporters, because the project does not use a Singleton. A monitor records with `buffer.add(TelemetryEvent.COMPILE_OK, "Hello.java")` and the report reads with `buffer.getEvents()`.


### Fields

| Field | Description |
|---|---|
| `private final List<TelemetryEvent> events` | All events recorded so far, in the order they were added. |

### Constructor and methods

#### EventBuffer.EventBuffer

`public EventBuffer()`

Creates an empty buffer. `TelemetryExtension` calls this once when the plugin starts.

#### EventBuffer.add

`public synchronized void add(String type, String detail)`

Records a new event stamped with the current time.

**Parameters**

- `type`: one of the `TelemetryEvent` type constants
- `detail`: extra information for this event type

#### EventBuffer.getEvents

`public synchronized List<TelemetryEvent> getEvents()`

Returns a snapshot of the events so far. The list is a copy, so the caller can read it while other threads keep adding events.

**Returns:** a copy of the recorded events, oldest first

## TelemetryEvent

Source: [TelemetryEvent.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/TelemetryEvent.java)

Holds one telemetry record: what happened, extra detail about it, and when it happened.

Instances are immutable, so they can be shared between threads without locking. The `String` constants in this class are the event types used across the plugin. The monitors do not normally call the constructor themselves. They call `EventBuffer.add()`, which stamps the event with the current time, and the report package reads the events back out of the buffer.


### Fields

| Field | Description |
|---|---|
| `public static final String PROJECT_OPEN` | Event type: a BlueJ project was opened. Detail is the project name. |
| `public static final String PROJECT_CLOSE` | Event type: a BlueJ project was closed. Detail is the project name. |
| `public static final String CLASS_CREATE` | Event type: a new class appeared in a project. Detail is the class name. |
| `public static final String CLASS_RENAME` | Event type: a class was renamed. Detail is `OldName -> NewName`. |
| `public static final String CLASS_DELETE` | Event type: a class was removed from a project. Detail is the class name. |
| `public static final String EDIT` | Event type: the text in a class's open editor changed. Detail is the class name. |
| `public static final String IDLE` | Event type: an open editor has not changed for two minutes. Detail is the class name. |
| `public static final String COMPILE_START` | Event type: a user-triggered compile began. Detail is the comma separated file names. |
| `public static final String COMPILE_OK` | Event type: a user-triggered compile succeeded. Detail is the comma separated file names. |
| `public static final String COMPILE_ERROR` | Event type: the compiler reported an error. Detail is `code|line|message`, e.g. `E02|12|';' expected`. |
| `public static final String COMPILE_FAILED` | Event type: a user-triggered compile finished with errors. Detail is the comma separated file names. |
| `public static final String METHOD_DEFINED` | Event type: a method was found in a class that compiled successfully. Detail is `ClassName.methodName`. |
| `public static final String RUN` | Event type: a method or constructor was run from BlueJ. Detail is `Class.method | status | result`. |
| `private final String type` | One of the event type constants, such as `COMPILE_OK`. |
| `private final String detail` | Extra information whose format depends on the event type. |
| `private final long timestamp` | When the event was recorded, in milliseconds since the epoch. |

### Constructor and methods

#### TelemetryEvent.TelemetryEvent

`public TelemetryEvent(String type, String detail, long timestamp)`

Creates an event with a fixed type, detail and time.

**Parameters**

- `type`: one of the event type constants
- `detail`: extra information for this event type
- `timestamp`: when the event happened, in milliseconds since the epoch

#### TelemetryEvent.getType

`public String getType()`

Returns the type of this event, which tells the report how to read the detail.

**Returns:** one of the event type constants of this class, such as `COMPILE_OK`

#### TelemetryEvent.getDetail

`public String getDetail()`

Returns the extra information stored with this event. What it holds depends on the type, as described on each type constant.

**Returns:** the detail text, for example a class name or `code|line|message`

#### TelemetryEvent.getTimestamp

`public long getTimestamp()`

Returns the time this event was recorded.

**Returns:** the time in milliseconds since the epoch, as given by `System.currentTimeMillis()`

## ErrorCodes

Source: [ErrorCodes.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/ErrorCodes.java)

Translates raw Java compiler messages into short error codes (E01 to E18, and E99 for anything else) and translates codes back into readable labels.

The report uses the codes to count how often each kind of error happened. All methods are static and the class keeps no state, so it is safe to call from any thread. For example, `codeFor("';' expected")` gives `E02` and `labelFor("E02")` gives `missing semicolon`.


### Fields

| Field | Description |
|---|---|
| `public static final String OTHER` | Code used when a compiler message matches none of the known errors. |
| `private static final String[][] TABLE` | Lookup table. Each row is `{code, readable label, lowercase text to find in the compiler message}`. The last row has no text to match, so it is never chosen by `codeFor()` and only provides the label for E99. |

### Constructor and methods

#### ErrorCodes.ErrorCodes

`public ErrorCodes()`

Creates an `ErrorCodes` object. All the methods are static, so there is no need to create one.

#### ErrorCodes.codeFor

`public static String codeFor(String message)`

Returns the error code for a compiler message by looking for known text in it. The first row of the table that matches wins.

**Parameters**

- `message`: the message from the Java compiler, may be `null`

**Returns:** the matching code such as `E02`, or `OTHER` if none match

#### ErrorCodes.labelFor

`public static String labelFor(String code)`

Returns the readable label for an error code, to show in the report.

**Parameters**

- `code`: an error code such as `E02`

**Returns:** the label such as `missing semicolon`, or `unknown` if the code is not in the table

