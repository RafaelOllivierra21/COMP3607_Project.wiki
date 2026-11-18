# API Reference

Every class in the project, with what each field and method is for. The text comes straight from the JavaDoc comments in the source, so the two always agree. To build the full JavaDoc pages, run `mvn javadoc:javadoc` and open `target/site/apidocs/index.html`.

## Telemetry collection (`comp3607.telemetry`)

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

### TelemetryExtension

Serves as the entry point of the BlueJ telemetry plugin and as the Facade for the whole system. Source: [TelemetryExtension.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/TelemetryExtension.java)

| Field | Purpose |
|---|---|
| `static long FINAL_REPORT_WAIT_MS` | How long BlueJ waits for the final report to be written when it closes, in milliseconds. |
| `EventBuffer buffer` | Shared buffer that every monitor records into and the exporters read from. |
| `Thread classSampler` | Background thread running the `ClassMonitor` scan. |
| `Thread editorSampler` | Background thread running the `EditorMonitor` sampling. |
| `File folder` | Folder the JSON and PDF reports are saved in. |
| `List<Exporter> exporters` | The exporters used for a full report: JSON and PDF. |
| `ExportRunner runner` | The single background thread that writes every report file. |
| `Thread autosaver` | Background thread that saves the JSON report every 60 seconds in case BlueJ crashes. |

| Method | What it does |
|---|---|
| <a id="telemetryextensiontelemetryextension"></a>`TelemetryExtension()` | Creates the extension. BlueJ calls this once when it loads the plugin. |
| <a id="telemetryextensiongetbuffer"></a>`EventBuffer getBuffer()` | Returns the shared buffer, for any class that needs to read or add events. |
| <a id="telemetryextensionstartup"></a>`void startup(BlueJ bluej)` | Registers the listeners, starts the background threads, and sets up the Tools menu and autosave. BlueJ calls this once when the plugin loads. |
| <a id="telemetryextensionpackageopened"></a>`void packageOpened(PackageEvent event)` | Records `TelemetryEvent.PROJECT_OPEN` with the project name. |
| <a id="telemetryextensionpackageclosing"></a>`void packageClosing(PackageEvent event)` | Records `TelemetryEvent.PROJECT_CLOSE` with the project name, or `unknown` if the project can no longer be read. |
| <a id="telemetryextensionterminate"></a>`void terminate()` | Stops the background threads and writes the final report. BlueJ calls this once when it closes. |
| <a id="telemetryextensioniscompatible"></a>`boolean isCompatible()` | Returns whether this plugin can run with the BlueJ that loaded it. The plugin needs version 3 or newer of BlueJ's extensions API. |
| <a id="telemetryextensiongetname"></a>`String getName()` | Returns the name BlueJ lists for this plugin. |
| <a id="telemetryextensiongetversion"></a>`String getVersion()` | Returns the version number BlueJ shows next to the plugin name. |
| <a id="telemetryextensiongetdescription"></a>`String getDescription()` | Returns the one line description BlueJ shows for this plugin. |
| <a id="telemetryextensiongeturl"></a>`URL getURL()` | Returns the web page BlueJ links to from the plugin's information, which is the project's GitHub page. |

### ClassMonitor

Watches the classes in the open projects and records what happens to them. It does two jobs: Source: [ClassMonitor.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/ClassMonitor.java)

| Field | Purpose |
|---|---|
| `static long INTERVAL_MS` | How long to wait between class list scans, in milliseconds. |
| `BlueJ bluej` | Entry point to BlueJ, used to list the open projects and their classes. |
| `EventBuffer buffer` | Shared buffer the class events are written into. |
| `Map<String, Set<String>> knownClasses` | Class names seen at the last scan, keyed by project name. |

| Method | What it does |
|---|---|
| <a id="classmonitorclassmonitor"></a>`ClassMonitor(BlueJ bluej, EventBuffer buffer)` | Creates the monitor. It does not start scanning until `run()` is started on a thread. |
| <a id="classmonitorrun"></a>`void run()` | Scans the class list every `INTERVAL_MS` milliseconds until the thread is interrupted. |
| <a id="classmonitorclassnamechanged"></a>`void classNameChanged(ClassEvent event)` | Records `TelemetryEvent.CLASS_RENAME` as `OldName -> NewName` and updates the remembered class names so the next scan does not report it as a new class. |
| <a id="classmonitorclassremoved"></a>`void classRemoved(ClassEvent event)` | Records `TelemetryEvent.CLASS_DELETE` and forgets the class. |
| <a id="classmonitorclassstatechanged"></a>`void classStateChanged(ClassEvent event)` | When a class has just compiled successfully, records `TelemetryEvent.METHOD_DEFINED` as `ClassName.methodName` for each method declared in it. |

### CompileMonitor

Listens to BlueJ's compiler as an Observer. BlueJ is the subject and calls this class back whenever a compile starts, succeeds, fails or reports an error. Source: [CompileMonitor.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/CompileMonitor.java)

| Field | Purpose |
|---|---|
| `EventBuffer buffer` | Shared buffer the compile events are written into. |

| Method | What it does |
|---|---|
| <a id="compilemonitorcompilemonitor"></a>`CompileMonitor(EventBuffer buffer)` | Creates the monitor. |
| <a id="compilemonitorcompilestarted"></a>`void compileStarted(CompileEvent event)` | Records `TelemetryEvent.COMPILE_START` with the names of the files being compiled. |
| <a id="compilemonitorcompilewarning"></a>`void compileWarning(CompileEvent event)` | Ignores compiler warnings. BlueJ requires this method, but warnings are not part of the report, so nothing is recorded. |
| <a id="compilemonitorcompileerror"></a>`void compileError(CompileEvent event)` | Records `TelemetryEvent.COMPILE_ERROR` as `code\|line\|message`, using `ErrorCodes.codeFor()` to work out the short error code. |
| <a id="compilemonitorcompilesucceeded"></a>`void compileSucceeded(CompileEvent event)` | Records `TelemetryEvent.COMPILE_OK` with the names of the files that compiled. |
| <a id="compilemonitorcompilefailed"></a>`void compileFailed(CompileEvent event)` | Records `TelemetryEvent.COMPILE_FAILED` with the names of the files that did not compile. |

### RunMonitor

Listens for finished method and constructor runs as an Observer of BlueJ. Source: [RunMonitor.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/RunMonitor.java)

| Field | Purpose |
|---|---|
| `EventBuffer buffer` | Shared buffer the run events are written into. |

| Method | What it does |
|---|---|
| <a id="runmonitorrunmonitor"></a>`RunMonitor(EventBuffer buffer)` | Creates the monitor. |
| <a id="runmonitorinvocationfinished"></a>`void invocationFinished(InvocationFinishedEvent event)` | Records `TelemetryEvent.RUN` when a run finishes. If BlueJ does not give a method name (constructors, exceptions, terminated runs) `unknown` is used. |

### EditorMonitor

Samples the open code editors every five seconds to record editing and idle time. Source: [EditorMonitor.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/EditorMonitor.java)

| Field | Purpose |
|---|---|
| `static long INTERVAL_MS` | How long to wait between samples, in milliseconds. |
| `static long IDLE_MS` | How long an editor must stay unchanged to count as idle, in milliseconds (two minutes). |
| `EditorState.lastHash (int)` | Hash of the editor text at the last sample. |
| `EditorState.lastChange (long)` | Time the text last changed, in milliseconds since the epoch. |
| `EditorState.idleReported (boolean)` | Whether `TelemetryEvent.IDLE` has already been recorded for this quiet period. |
| `BlueJ bluej` | Entry point to BlueJ, used to list the open projects and their classes. |
| `EventBuffer buffer` | Shared buffer the edit and idle events are written into. |
| `Map<String, EditorState> states` | State of each open editor, keyed by `projectName:ClassName`. |

| Method | What it does |
|---|---|
| <a id="editormonitoreditormonitor"></a>`EditorMonitor(BlueJ bluej, EventBuffer buffer)` | Creates the monitor. It does not start sampling until `run()` is started on a thread. |
| <a id="editormonitorrun"></a>`void run()` | Samples the editors every `INTERVAL_MS` milliseconds until the thread is interrupted. |

### EventBuffer

Stores the `TelemetryEvent`s recorded during a session and keeps them safe to use from several threads at once. Source: [EventBuffer.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/EventBuffer.java)

| Field | Purpose |
|---|---|
| `List<TelemetryEvent> events` | All events recorded so far, in the order they were added. |

| Method | What it does |
|---|---|
| <a id="eventbuffereventbuffer"></a>`EventBuffer()` | Creates an empty buffer. `TelemetryExtension` calls this once when the plugin starts. |
| <a id="eventbufferadd"></a>`void add(String type, String detail)` | Records a new event stamped with the current time. |
| <a id="eventbuffergetevents"></a>`List<TelemetryEvent> getEvents()` | Returns a snapshot of the events so far. The list is a copy, so the caller can read it while other threads keep adding events. |

### TelemetryEvent

Holds one telemetry record: what happened, extra detail about it, and when it happened. Source: [TelemetryEvent.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/TelemetryEvent.java)

| Field | Purpose |
|---|---|
| `static String PROJECT_OPEN` | Event type: a BlueJ project was opened. Detail is the project name. |
| `static String PROJECT_CLOSE` | Event type: a BlueJ project was closed. Detail is the project name. |
| `static String CLASS_CREATE` | Event type: a new class appeared in a project. Detail is the class name. |
| `static String CLASS_RENAME` | Event type: a class was renamed. Detail is `OldName -> NewName`. |
| `static String CLASS_DELETE` | Event type: a class was removed from a project. Detail is the class name. |
| `static String EDIT` | Event type: the text in a class's open editor changed. Detail is the class name. |
| `static String IDLE` | Event type: an open editor has not changed for two minutes. Detail is the class name. |
| `static String COMPILE_START` | Event type: a user-triggered compile began. Detail is the comma separated file names. |
| `static String COMPILE_OK` | Event type: a user-triggered compile succeeded. Detail is the comma separated file names. |
| `static String COMPILE_ERROR` | Event type: the compiler reported an error. Detail is `code\|line\|message`, e.g. |
| `static String COMPILE_FAILED` | Event type: a user-triggered compile finished with errors. Detail is the comma separated file names. |
| `static String METHOD_DEFINED` | Event type: a method was found in a class that compiled successfully. Detail is `ClassName.methodName`. |
| `static String RUN` | Event type: a method or constructor was run from BlueJ. Detail is `Class.method \| status \| result`. |
| `String type` | One of the event type constants, such as `COMPILE_OK`. |
| `String detail` | Extra information whose format depends on the event type. |
| `long timestamp` | When the event was recorded, in milliseconds since the epoch. |

| Method | What it does |
|---|---|
| <a id="telemetryeventtelemetryevent"></a>`TelemetryEvent(String type, String detail, long timestamp)` | Creates an event with a fixed type, detail and time. |
| <a id="telemetryeventgettype"></a>`String getType()` | Returns the type of this event, which tells the report how to read the detail. |
| <a id="telemetryeventgetdetail"></a>`String getDetail()` | Returns the extra information stored with this event. What it holds depends on the type, as described on each type constant. |
| <a id="telemetryeventgettimestamp"></a>`long getTimestamp()` | Returns the time this event was recorded. |

### ErrorCodes

Translates raw Java compiler messages into short error codes (E01 to E18, and E99 for anything else) and translates codes back into readable labels. Source: [ErrorCodes.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/ErrorCodes.java)

| Field | Purpose |
|---|---|
| `static String OTHER` | Code used when a compiler message matches none of the known errors. |
| `static String[][] TABLE` | Lookup table. Each row is `{code, readable label, lowercase text to find in the compiler message}`. |

| Method | What it does |
|---|---|
| <a id="errorcodeserrorcodes"></a>`ErrorCodes()` | Creates an `ErrorCodes` object. All the methods are static, so there is no need to create one. |
| <a id="errorcodescodefor"></a>`static String codeFor(String message)` | Returns the error code for a compiler message by looking for known text in it. The first row of the table that matches wins. |
| <a id="errorcodeslabelfor"></a>`static String labelFor(String code)` | Returns the readable label for an error code, to show in the report. |

## Report package (`comp3607.telemetry.report`)

> **TODO (Rafael):** add one section per class in the `report` package, in the same format as above: a one-sentence role, a Fields table and a Methods table (`AbstractExporter`, `Exporter`, `JsonExporter`, `PdfExporter`, `Command`, `ExportCommand`, `ExportRunner`, `AutosaveTimer`, `TelemetryMenu`, `SessionAggregator`, `SessionSummary`, `DetailParser`). Delete this note when done.

