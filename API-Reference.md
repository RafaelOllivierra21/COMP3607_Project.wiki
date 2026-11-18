# API Reference

Every class in the project, with what each field and method is for. The text comes straight from the JavaDoc comments in the source, so the two always agree. To build the full JavaDoc pages, run `mvn clean javadoc:javadoc` and open `target/reports/apidocs/index.html`.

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
| `ReportLocation location` | Decides which folder the reports are saved in and what they are called. |
| `List<Exporter> exporters` | The exporters used for a full report: JSON and PDF. |
| `ExportRunner runner` | The single background thread that writes every report file. |
| `Thread autosaver` | Background thread that saves the JSON report every 60 seconds in case BlueJ crashes. |

| Method | What it does |
|---|---|
| <a id="telemetryextensiontelemetryextension"></a>`TelemetryExtension()` | Creates the extension. BlueJ calls this once when it loads the plugin. |
| <a id="telemetryextensiongetbuffer"></a>`EventBuffer getBuffer()` | Returns the shared buffer, for any class that needs to read or add events. |
| <a id="telemetryextensionstartup"></a>`void startup(BlueJ bluej)` | Registers the listeners, starts the background threads, and sets up the Tools menu and autosave. BlueJ calls this once when the plugin loads. |
| <a id="telemetryextensionpackageopened"></a>`void packageOpened(PackageEvent event)` | Records `TelemetryEvent.PROJECT_OPEN` with the project name, and points `ReportLocation` at this project's folder so reports are saved there. |
| <a id="telemetryextensionpackageclosing"></a>`void packageClosing(PackageEvent event)` | Records `TelemetryEvent.PROJECT_CLOSE` with the project name, or `unknown` if the project can no longer be read. |
| <a id="telemetryextensionterminate"></a>`void terminate()` | Stops the background threads and writes the final report. BlueJ calls this once when it closes. |
| <a id="telemetryextensioniscompatible"></a>`boolean isCompatible()` | Returns whether this plugin can run with the BlueJ that loaded it. The plugin needs version 3 or newer of BlueJ's extensions API. |
| <a id="telemetryextensiongetname"></a>`String getName()` | Returns the name BlueJ lists for this plugin. |
| <a id="telemetryextensiongetversion"></a>`String getVersion()` | Returns the version number BlueJ shows next to the plugin name. |
| <a id="telemetryextensiongetdescription"></a>`String getDescription()` | Returns the one line description BlueJ shows for this plugin. |
| <a id="telemetryextensiongeturl"></a>`URL getURL()` | Returns the web page BlueJ links to from the plugin's information, which is the project's GitHub page. |

### ClassMonitor

Watches the classes in the open projects and records what happens to them. It does this in two ways: as an Observer it is called back when a class is renamed, removed or finishes compiling, and on its own thread it scans the class list every five seconds to spot new classes. Source: [ClassMonitor.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/ClassMonitor.java)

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

| Class | Role |
|---|---|
| [`Exporter`](#exporter) | Strategy interface: one way of saving a report |
| [`AbstractExporter`](#abstractexporter) | Template Method base class that fixes the order a report is written in |
| [`JsonExporter`](#jsonexporter) | Concrete strategy that writes the JSON report |
| [`PdfExporter`](#pdfexporter) | Concrete strategy that writes the PDF report |
| [`Command`](#command) | Command interface: one job for the export thread |
| [`ExportCommand`](#exportcommand) | The concrete command: summarise the events and run each exporter |
| [`ExportRunner`](#exportrunner) | Invoker that runs commands one at a time on its own thread |
| [`TelemetryMenu`](#telemetrymenu) | Tools menu item that queues a snapshot report |
| [`AutosaveTimer`](#autosavetimer) | Thread that queues a JSON backup every 60 seconds |
| [`ReportLocation`](#reportlocation) | Decides the folder and file name of every report |
| [`SessionAggregator`](#sessionaggregator) | Works out the session totals from the events |
| [`SessionSummary`](#sessionsummary) | Holds the totals for one session, ready to be written |
| [`DetailParser`](#detailparser) | Splits an event's detail string into separate fields |

### Exporter

The Strategy pattern interface, one way of saving a session's report to a file. `ExportCommand` only knows this interface, so a new format can be added without changing the command. Source: [Exporter.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/Exporter.java)

No fields.

| Method | What it does |
|---|---|
| <a id="exporterexport"></a>`File export(SessionSummary summary, File folder, String name)` | Writes the report for a session into a folder and returns the file. The folder is made if it does not exist, a file with the same name is replaced, and each exporter adds its own extension to `name`. Throws `IOException` if the folder or file cannot be written. |

### AbstractExporter

The Template Method pattern base class for every exporter. `export()` is final, so the order the parts of a report are written in is fixed in one place and subclasses only fill in the steps. Source: [AbstractExporter.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/AbstractExporter.java)

No fields.

| Method | What it does |
|---|---|
| <a id="abstractexporterabstractexporter"></a>`protected AbstractExporter()` | Only called by subclasses through `super()`, since an abstract class cannot be made directly. |
| <a id="abstractexporterexport"></a>`final File export(SessionSummary summary, File folder, String name)` | The template method. Makes the folder, then calls `start`, `writeSessionInfo`, `writeCompileInfo`, `writeRunInfo`, `writeTimeline`, `writeEvents` and `finish` in that order, and returns the finished file. |
| <a id="abstractexportergetextension"></a>`abstract String getExtension()` | Required step. Gives the file extension for the format without the dot, eg `json` or `pdf`. |
| <a id="abstractexporterstart"></a>`abstract void start(File file)` | Required step, always first. Gets ready to write to the file, eg opens a document or starts an empty object. |
| <a id="abstractexporterwritesessioninfo"></a>`abstract void writeSessionInfo(SessionSummary summary)` | Required step. Writes the student ID placeholder, the session times, active and idle time, and the edit numbers. |
| <a id="abstractexporterwritecompileinfo"></a>`abstract void writeCompileInfo(SessionSummary summary)` | Required step. Writes the compile attempts, the successes and how many times each error code came up. |
| <a id="abstractexporterwriteruninfo"></a>`void writeRunInfo(SessionSummary summary)` | Hook for the run summary. Does nothing unless a subclass overrides it. |
| <a id="abstractexporterwritetimeline"></a>`void writeTimeline(SessionSummary summary)` | Hook for the class and method timeline. Does nothing unless a subclass overrides it. |
| <a id="abstractexporterwriteevents"></a>`void writeEvents(SessionSummary summary)` | Hook for the full list of events. Does nothing unless a subclass overrides it. |
| <a id="abstractexporterfinish"></a>`abstract void finish()` | Required step, always last. Saves and closes everything, so the file is complete on disk once it returns. |

All the steps and hooks are `protected`, so only the class and its subclasses can call them. Every step except `getExtension()` can throw `IOException`.

### JsonExporter

Writes a session out as a pretty printed JSON file using Gson. It is a concrete strategy for `Exporter` and a subclass of `AbstractExporter`, and it uses the run summary and events hooks. Source: [JsonExporter.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/JsonExporter.java)

| Field | Purpose |
|---|---|
| `File file` | File being written, set in `start()`. |
| `JsonObject root` | JSON object built up as each step runs, then saved in `finish()`. |

| Method | What it does |
|---|---|
| <a id="jsonexporterjsonexporter"></a>`JsonExporter()` | Makes a JSON exporter. One is made in `TelemetryExtension.startup()` and reused for every export. |
| <a id="jsonexportergetextension"></a>`String getExtension()` | Returns `json`. |
| <a id="jsonexporterstart"></a>`void start(File file)` | Remembers the file and starts a new empty JSON object. Nothing is written to disk yet. |
| <a id="jsonexporterwritesessioninfo"></a>`void writeSessionInfo(SessionSummary summary)` | Adds `student_id`, `project_name`, `session_start`, `session_end`, `session_duration`, `active_time`, `idle_time`, `edit_count` and `edits_per_minute` (rounded to 2 places). |
| <a id="jsonexporterwritecompileinfo"></a>`void writeCompileInfo(SessionSummary summary)` | Adds `total_compilations`, `successful_compilations`, `error_counts` (each code with its count) and `compile_intervals`. |
| <a id="jsonexporterwriteruninfo"></a>`void writeRunInfo(SessionSummary summary)` | Overrides the hook. Adds `run_summary` with the total runs and how many ended normally, with an exception, terminated or unknown. |
| <a id="jsonexporterwriteevents"></a>`void writeEvents(SessionSummary summary)` | Overrides the hook. Adds every event to `events`, with compile errors, runs and renames split into their own fields by `DetailParser`. |
| <a id="jsonexporterfinish"></a>`void finish()` | Writes the finished JSON to the file in UTF-8, replacing the file if it is already there. |

The keys come out in this order: student_id, project_name, session_start, session_end, session_duration, active_time, idle_time, edit_count, edits_per_minute, total_compilations, successful_compilations, error_counts, compile_intervals, run_summary and events. Times are in milliseconds. The class is not thread safe, which is fine because `ExportRunner` only ever runs one export at a time.

### PdfExporter

Makes the A4 PDF report for a session using OpenPDF, kept to 2 pages at most. It is a concrete strategy for `Exporter` and a subclass of `AbstractExporter`, and it uses the run summary and timeline hooks. Source: [PdfExporter.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/PdfExporter.java)

| Field | Purpose |
|---|---|
| `static int MAX_TIMELINE_ROWS` | Most rows shown in the timeline table (18), so the report stays within 2 pages. Extra rows are left out with a note pointing to the JSON file. |
| `static Font TITLE_FONT` | Font for the report title. |
| `static Font HEADING_FONT` | Font for the section headings. |
| `static Font BOLD_FONT` | Font for table labels and column headers. |
| `static Font TEXT_FONT` | Font for normal text and table values. |
| `Document document` | PDF being built, opened in `start()` and closed in `finish()`. |
| `PdfWriter writer` | Writer for the document, also used to draw the bar chart. |

| Method | What it does |
|---|---|
| <a id="pdfexporterpdfexporter"></a>`PdfExporter()` | Makes a PDF exporter. One is made in `TelemetryExtension.startup()` and reused for every export. |
| <a id="pdfexportergetextension"></a>`String getExtension()` | Returns `pdf`. |
| <a id="pdfexporterstart"></a>`void start(File file)` | Opens a new A4 document on the file and adds the title. |
| <a id="pdfexporterwritesessioninfo"></a>`void writeSessionInfo(SessionSummary summary)` | Adds the header (student ID, project name and session times) and the "Active vs idle time" table: session length, active and idle time, edits, edits per active minute, compile attempts, successful compiles and the success rate. |
| <a id="pdfexporterwritecompileinfo"></a>`void writeCompileInfo(SessionSummary summary)` | Adds the "Errors by code" table with each code, its label and its count, and a bar chart of the counts under it. If there were no errors it just says so. |
| <a id="pdfexporterwriteruninfo"></a>`void writeRunInfo(SessionSummary summary)` | Overrides the hook. Adds the "Program runs" table: one header row and one row of counts. |
| <a id="pdfexporterwritetimeline"></a>`void writeTimeline(SessionSummary summary)` | Overrides the hook. Adds the "Class and method timeline" table in the order things happened, showing at most `MAX_TIMELINE_ROWS` rows. |
| <a id="pdfexporterfinish"></a>`void finish()` | Closes the document, which writes the finished PDF to the file. |

`PdfExporter` does not override `writeEvents()`, so the full event list only goes in the JSON. Like `JsonExporter`, it is not thread safe and relies on the single export thread.

### Command

The Command pattern interface, one job that the export thread can run later. Senders make a command and hand it to `ExportRunner`, so they never wait for the work to finish. Source: [Command.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/Command.java)

No fields.

| Method | What it does |
|---|---|
| <a id="commandexecute"></a>`void execute()` | Does the job. It is called on the export thread, not the BlueJ thread. Implementations catch and log their own errors, because an exception thrown out of here would stop the export thread. |

### ExportCommand

One export job. When it runs it copies the events recorded so far, works out the totals with `SessionAggregator`, and writes one file per `Exporter` into the given folder. Source: [ExportCommand.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/ExportCommand.java)

| Field | Purpose |
|---|---|
| `EventBuffer buffer` | Buffer the events are copied from when the command runs. |
| `List<Exporter> exporters` | Exporters to run. Each one writes its own file. |
| `File folder` | Folder the files are written to. |
| `String name` | File name without the extension. Each exporter adds its own. |
| `SessionAggregator aggregator` | Works out the session totals from the copied events. |

| Method | What it does |
|---|---|
| <a id="exportcommandexportcommand"></a>`ExportCommand(EventBuffer buffer, List<Exporter> exporters, File folder, String name)` | Makes an export job. Nothing is read or written until `execute()` is called. |
| <a id="exportcommandexecute"></a>`void execute()` | Copies the events, works out the totals with the session end set to now, and writes every file. If one exporter fails, the error is printed to the BlueJ log and the rest still run. |

### ExportRunner

The invoker in the Command pattern. It runs export commands one at a time on its own background thread, in the order they were submitted, so writing files never freezes the BlueJ window. Source: [ExportRunner.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/ExportRunner.java)

| Field | Purpose |
|---|---|
| `static String THREAD_NAME` | Name given to the background thread, `telemetry-export`. |
| `LinkedBlockingQueue<Command> queue` | Commands waiting to run. Safe for the BlueJ, autosave and export threads to use at the same time. |
| `Thread thread` | The background thread that runs the commands, made in `start()`. |
| `volatile boolean stopping` | Set to true by `finish()` so the thread stops once the queue is empty. |

| Method | What it does |
|---|---|
| <a id="exportrunnerexportrunner"></a>`ExportRunner()` | Makes a runner with an empty queue. The thread does not start until `start()` is called. |
| <a id="exportrunnerstart"></a>`void start()` | Starts the background thread. It is a daemon thread, so it never keeps BlueJ open by itself. Call it once, before submitting anything. |
| <a id="exportrunnersubmit"></a>`void submit(Command command)` | Adds a command to the end of the queue and returns straight away. Safe to call from any thread. |
| <a id="exportrunnerrun"></a>`void run()` | The export thread's loop. Takes commands off the queue and runs them in order until `finish()` has been called and the queue is empty. Not meant to be called directly. |
| <a id="exportrunnerfinish"></a>`void finish(Command lastCommand, long maxWaitMillis)` | Queues the last command, tells the thread to stop once the queue is empty, then waits up to `maxWaitMillis` for it. Used when BlueJ closes so the final report is written before shutdown. |

### TelemetryMenu

Adds "Export telemetry report" to the BlueJ Tools menu, so a JSON and PDF snapshot of the session so far can be saved at any time. Source: [TelemetryMenu.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/TelemetryMenu.java)

| Field | Purpose |
|---|---|
| `static String MENU_TEXT` | Text shown on the item in the Tools menu. |
| `EventBuffer buffer` | Buffer the snapshot is taken from. |
| `ExportRunner runner` | Background runner the export command is handed to. |
| `List<Exporter> exporters` | Exporters used for a snapshot, JSON and PDF. |
| `ReportLocation location` | Says which folder to save in and what to call the files. |

| Method | What it does |
|---|---|
| <a id="telemetrymenutelemetrymenu"></a>`TelemetryMenu(EventBuffer buffer, ExportRunner runner, List<Exporter> exporters, ReportLocation location)` | Makes the menu generator. Nothing is exported until the item is clicked. |
| <a id="telemetrymenugettoolsmenuitem"></a>`MenuItem getToolsMenuItem(BPackage bPackage)` | Makes the Tools menu item. BlueJ can ask for it more than once, eg once per project window, so a new item is made every time. |
| <a id="telemetrymenuhandle"></a>`void handle(ActionEvent event)` | Runs when the item is clicked. Queues a snapshot export named `<Project>_snapshot_<time>`, then shows a small message saying which files are being saved and where. It runs on the BlueJ window thread, so it only queues the work and returns straight away. |

### AutosaveTimer

Saves a JSON backup of the session every 60 seconds in case BlueJ crashes before the final report is written. The backup is called `<Project>_autosave.json` and is overwritten each time. Source: [AutosaveTimer.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/AutosaveTimer.java)

| Field | Purpose |
|---|---|
| `static long INTERVAL_MS` | Time between backups, in milliseconds (60 seconds). |
| `EventBuffer buffer` | Buffer each backup is taken from. |
| `ExportRunner runner` | Background runner the export command is handed to. |
| `List<Exporter> exporters` | Exporters used for the backup, normally just JSON. |
| `ReportLocation location` | Says which folder to save in and what to call the file. |

| Method | What it does |
|---|---|
| <a id="autosavetimerautosavetimer"></a>`AutosaveTimer(EventBuffer buffer, ExportRunner runner, List<Exporter> exporters, ReportLocation location)` | Makes the timer. Nothing happens until it is run on a thread. |
| <a id="autosavetimerrun"></a>`void run()` | Waits 60 seconds, queues a backup, and repeats until the thread is interrupted. The folder and name are read on every tick, so the backup follows the project if a different one is opened. |

### ReportLocation

Decides where reports get saved and what they are called. Reports go into the folder of the BlueJ project being worked on and every file name starts with the project name. Source: [ReportLocation.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/ReportLocation.java)

| Field | Purpose |
|---|---|
| `static String NO_PROJECT` | Name put at the front of report files when no project has been opened yet, `no_project`. |
| `static String TIME_PATTERN` | Date and time pattern added to the end of timed file names, `yyyy-MM-dd_HH-mm-ss`. |
| `File defaultFolder` | Folder used until a project is opened, the `BlueJTelemetry` folder in the user's home. |
| `File projectFolder` | Folder of the last project that was opened, null until one opens. |
| `String projectName` | Name of the last project that was opened, null until one opens. |

| Method | What it does |
|---|---|
| <a id="reportlocationreportlocation"></a>`ReportLocation(File defaultFolder)` | Makes a location with no project yet, so reports go to the default folder for now. |
| <a id="reportlocationsetproject"></a>`void setProject(File folder, String name)` | Switches reports over to a newly opened project. It is not cleared when the project closes, so the final report still goes to that project when BlueJ shuts down. |
| <a id="reportlocationgetfolder"></a>`File getFolder()` | Returns the last opened project's folder, or the default folder if none has opened. |
| <a id="reportlocationgetprojectname"></a>`String getProjectName()` | Returns the last opened project's name, or `no_project` if none has opened. |
| <a id="reportlocationname"></a>`String name(String kind)` | Builds a file name with no time in it, eg `TelemetryTest_autosave`, so the autosave overwrites the same file. |
| <a id="reportlocationnamewithtime"></a>`String nameWithTime(String kind)` | Builds a file name that ends with the current date and time, eg `TelemetryTest_final_2026-11-17_18-05-37`, so snapshots and final reports never overwrite each other. |

Every method is `synchronized`, because the BlueJ thread sets the project while the autosave and menu read it.

### SessionAggregator

Works out all the session totals from the list of events in the buffer. All the maths for the reports is in this one class, so it can be tested without BlueJ running. Source: [SessionAggregator.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/SessionAggregator.java)

| Field | Purpose |
|---|---|
| `static long IDLE_LIMIT` | A gap with no edits this long or longer counts as idle, 2 minutes in milliseconds. |

| Method | What it does |
|---|---|
| <a id="sessionaggregatorsessionaggregator"></a>`SessionAggregator()` | Makes an aggregator. It keeps no state between calls, so one can be reused for any number of sessions. |
| <a id="sessionaggregatorsummarise"></a>`SessionSummary summarise(List<TelemetryEvent> events, long endTime)` | Builds a new summary from the session's events with every total filled in. The list is only read, never changed. `endTime` is the export time or when BlueJ closed. |

How the totals are worked out:

- **Session start** is the first `PROJECT_OPEN`, or the first event if no project was opened.
- **Project name** is the last project opened, so it matches the folder the files are saved in.
- **Idle time** adds up every gap of 2 minutes or more between edits. The session start and end count as edits, so the time before the first edit and after the last one is checked too.
- **Edit count** counts the `EDIT` events from the session start onwards.
- **Compiles** count `COMPILE_OK` and `COMPILE_FAILED` as attempts. `COMPILE_ERROR` fires once per error, so it only goes into the error counts.
- **Timeline** keeps class creations and only the first time each method shows up, because the class monitor reports every method again after each compile.

### SessionSummary

Holds all the totals for one session so they are ready to be written out. It is only a data holder, so the exporters never have to work anything out themselves. All times are in milliseconds. Source: [SessionSummary.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/SessionSummary.java)

| Field | Purpose |
|---|---|
| `static String STUDENT_ID_PLACEHOLDER` | Put in place of the student ID, `STUDENT_ID`, because BlueJ does not know who the student is. |
| `static long MILLIS_PER_MINUTE` | Number of milliseconds in one minute, used for the edit rate. |
| `String projectName` | Name of the BlueJ project the session was for, or `no_project` if none was opened. |
| `long sessionStart` | When the session started, which is when the first project opened. |
| `long sessionEnd` | When the session ended, which is the export time or when BlueJ closed. |
| `long idleTime` | Total of every gap of 2 minutes or more with no edits. |
| `int editCount` | How many `EDIT` events there were. One edit means a class's text changed during a 5 second editor check. |
| `int totalCompilations` | Compile attempts, which is successful plus failed compiles. |
| `int successfulCompilations` | Compiles that finished with no errors. |
| `Map<String, Integer> errorCounts` | How many times each error code came up, eg `E01` to 3. Sorted by code. |
| `List<Long> compileIntervals` | Time between each pair of finished compiles, in the order they happened. |
| `int totalRuns` | Every run of a method or constructor. |
| `int normalRuns` | Runs that finished normally. |
| `int exceptionRuns` | Runs that ended with an exception. |
| `int terminatedRuns` | Runs the student stopped before they finished. |
| `int unknownRuns` | Runs where BlueJ did not give a status. |
| `List<TelemetryEvent> timeline` | Class creations and the first time each method was defined, in the order they happened. |
| `List<TelemetryEvent> events` | Every event collected in the session, kept so the JSON can list them all. |

| Method | What it does |
|---|---|
| <a id="sessionsummarysessionsummary"></a>`SessionSummary()` | Makes an empty summary with every total at 0 and empty lists. `SessionAggregator` fills it in. |
| <a id="sessionsummarygetstudentid"></a>`String getStudentId()` | Returns the student ID placeholder, since the real ID is not known. |
| <a id="sessionsummarygetprojectname"></a>`String getProjectName()` | Returns the name of the project the session was for, or `no_project`. |
| <a id="sessionsummarygetsessionstart"></a>`long getSessionStart()` | Returns when the session started, as a clock time. |
| <a id="sessionsummarygetsessionend"></a>`long getSessionEnd()` | Returns when the session ended, as a clock time. |
| <a id="sessionsummarygetsessionduration"></a>`long getSessionDuration()` | Returns how long the session lasted, end minus start. |
| <a id="sessionsummarygetidletime"></a>`long getIdleTime()` | Returns the total idle time. |
| <a id="sessionsummarygetactivetime"></a>`long getActiveTime()` | Returns the active coding time, which is the session length minus the idle time. |
| <a id="sessionsummarygeteditcount"></a>`int getEditCount()` | Returns how many edits there were in the session. |
| <a id="sessionsummarygeteditsperminute"></a>`double getEditsPerMinute()` | Works out the edits per minute of active time, or 0 if there was no active time. This is used as the typing cadence because BlueJ's extensions API has no keystroke events. |
| <a id="sessionsummarygettotalcompilations"></a>`int getTotalCompilations()` | Returns the compile attempts, successful plus failed. |
| <a id="sessionsummarygetsuccessfulcompilations"></a>`int getSuccessfulCompilations()` | Returns the compiles that finished with no errors. |
| <a id="sessionsummarygetcompilesuccessrate"></a>`double getCompileSuccessRate()` | Works out the percentage of compile attempts that worked, from 0 to 100, or 0 if nothing was compiled. |
| <a id="sessionsummarygeterrorcounts"></a>`Map<String, Integer> getErrorCounts()` | Returns each error code with how many times it came up, sorted by code. |
| <a id="sessionsummaryadderror"></a>`void addError(String code)` | Adds one to the count for an error code, starting it at 1 the first time it shows up. |
| <a id="sessionsummarygetcompileintervals"></a>`List<Long> getCompileIntervals()` | Returns the time between each pair of finished compiles. |
| <a id="sessionsummaryaddcompileinterval"></a>`void addCompileInterval(long interval)` | Adds the gap since the last finished compile to the end of the list. |
| <a id="sessionsummarygettotalruns"></a>`int getTotalRuns()` | Returns how many runs there were. |
| <a id="sessionsummarygetnormalruns"></a>`int getNormalRuns()` | Returns the runs that finished normally. |
| <a id="sessionsummarygetexceptionruns"></a>`int getExceptionRuns()` | Returns the runs that ended with an exception. |
| <a id="sessionsummarygetterminatedruns"></a>`int getTerminatedRuns()` | Returns the runs the student stopped early. |
| <a id="sessionsummarygetunknownruns"></a>`int getUnknownRuns()` | Returns the runs with no status from BlueJ. |
| <a id="sessionsummarygettimeline"></a>`List<TelemetryEvent> getTimeline()` | Returns the class creations and first method definitions in time order. |
| <a id="sessionsummaryaddtimelineevent"></a>`void addTimelineEvent(TelemetryEvent event)` | Adds a class creation or a method's first definition to the end of the timeline. |
| <a id="sessionsummarygetevents"></a>`List<TelemetryEvent> getEvents()` | Returns every event collected in the session. |
| <a id="sessionsummarysetevents"></a>`void setEvents(List<TelemetryEvent> events)` | Stores a copy of the session's events, so later changes to the given list do not change the summary. |

There is also a setter for each count and time (`setProjectName`, `setSessionStart`, `setSessionEnd`, `setIdleTime`, `setEditCount`, `setTotalCompilations`, `setSuccessfulCompilations`, `setTotalRuns`, `setNormalRuns`, `setExceptionRuns`, `setTerminatedRuns`, `setUnknownRuns`). Only `SessionAggregator` calls them. Duration, active time, edits per minute and the success rate have no fields of their own. They are worked out each time from the other values, so they always agree.

### DetailParser

Splits the detail strings that the monitors save in each event into separate fields, for the JSON and the totals. Every method is static and copes with null or badly formed text by giving back a safe default instead of throwing, so one odd event can never stop a report from being written. Source: [DetailParser.java](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/report/DetailParser.java)

| Field | Purpose |
|---|---|
| `static String ERROR_SEP` | Separator between the parts of a compile error detail, `\|`. |
| `static String RUN_SEP` | Separator between the parts of a run detail, ` \| ` with a space on each side. |
| `static String RENAME_SEP` | Separator between the old and new name in a rename detail, ` -> `. |

| Method | What it does |
|---|---|
| <a id="detailparsererrorcode"></a>`static String errorCode(String detail)` | Gets the error code from a compile error detail, eg `E01` from `E01\|12\|cannot find symbol`. Gives `E99` if it cannot be found. |
| <a id="detailparsererrorline"></a>`static int errorLine(String detail)` | Gets the line number from a compile error detail, eg 12. Gives -1 if it is missing or not a number. |
| <a id="detailparsererrormessage"></a>`static String errorMessage(String detail)` | Gets the compiler's message, eg `cannot find symbol`. Everything after the second bar is kept, so a bar inside the message is not lost. |
| <a id="detailparserruntarget"></a>`static String runTarget(String detail)` | Gets what was run from a run detail, eg `Counter.increment` from `Counter.increment \| normal \| 5`. |
| <a id="detailparserrunstatus"></a>`static String runStatus(String detail)` | Gets how a run ended: `normal`, `exception`, `terminated`, or `unknown` if the status cannot be found. |
| <a id="detailparserrunresult"></a>`static String runResult(String detail)` | Gets the returned value from a run detail, eg `5`, or an empty string if there is none. |
| <a id="detailparseroldname"></a>`static String oldName(String detail)` | Gets a class's name before it was renamed, eg `Counter` from `Counter -> Tally`. |
| <a id="detailparsernewname"></a>`static String newName(String detail)` | Gets a class's new name after it was renamed, eg `Tally`. |

The constructor is private, so a `DetailParser` can never be made.

