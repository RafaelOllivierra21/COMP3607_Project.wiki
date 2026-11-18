# Observer Pattern

## What the pattern is

The Observer pattern lets many objects react when something happens in another object, without that object knowing who is listening. The object being watched is the **subject**. Each object that wants to hear about changes is an **observer**. Observers register with the subject once, and the subject calls them back whenever something happens.

## Where it is used

BlueJ already works this way for its extensions. It keeps lists of listeners and calls them when the user compiles, runs code, changes a class or opens a project. The plugin uses this by making each of its monitors an observer.

| Role | Class | Listener interface from BlueJ | What BlueJ tells it |
|---|---|---|---|
| Subject | `BlueJ` (library class) | | Keeps the listeners and calls them |
| Observer | [`CompileMonitor`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/CompileMonitor.java) | `CompileListener` | A compile started, succeeded, failed, or the compiler reported an error |
| Observer | [`RunMonitor`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/RunMonitor.java) | `InvocationFinishedListener` | A method or constructor finished running |
| Observer | [`ClassMonitor`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/ClassMonitor.java) | `ClassListener` | A class was renamed, removed, or finished compiling |
| Observer | [`TelemetryExtension`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/TelemetryExtension.java) | `PackageListener` | A project was opened or is closing |

[`EditorMonitor`](https://github.com/RafaelOllivierra21/COMP3607_Project/blob/main/src/main/java/comp3607/telemetry/EditorMonitor.java) is **not** an observer. BlueJ has no event for typing, so it checks the open editors every 5 seconds on its own thread instead.

## Class diagram

![Observer class diagram](images/observer-class-diagram.png)

The classes marked as external belong to the BlueJ Extensions API. The four monitors implement the listener interfaces and write what they hear into the shared [`EventBuffer`](API-Reference-Part-1#eventbuffer).

## How it works

1. **Register.** When BlueJ loads the plugin it calls [`TelemetryExtension.startup()`](API-Reference-Part-1#telemetryextensionstartup). That method creates each monitor and registers it with BlueJ.
2. **Notify.** When the user does something, BlueJ calls the matching method on every registered listener and passes an event object that describes what happened.
3. **Record.** The monitor reads the event object and adds one `TelemetryEvent` to the `EventBuffer`. It does nothing else. Writing files is done later by the report package.

## Code

### Registering the observers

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

### Being notified: compile errors

From [`CompileMonitor.compileError()`](API-Reference-Part-1#compilemonitorcompileerror). BlueJ calls this method when the compiler finds an error:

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
- [`ErrorCodes.codeFor()`](API-Reference-Part-1#errorcodescodefor) turns the compiler message into a short code such as `E02`.
- The monitor only records the event. It does not decide what the report shows.

### Being notified: runs

From [`RunMonitor.invocationFinished()`](API-Reference-Part-1#runmonitorinvocationfinished). BlueJ calls this method each time a method or constructor finishes running:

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

### Being notified: class changes

From [`ClassMonitor.classRemoved()`](API-Reference-Part-1#classmonitorclassremoved):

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
- `ClassMonitor` also implements [`classNameChanged()`](API-Reference-Part-1#classmonitorclassnamechanged) and [`classStateChanged()`](API-Reference-Part-1#classmonitorclassstatechanged), which records `METHOD_DEFINED` when a class compiles.

## Benefits of using the pattern here

- **No polling for events BlueJ already announces.** The monitors do no work until BlueJ calls them.
- **Loose coupling.** BlueJ does not know what the monitors do with the events, and the monitors do not know about each other or about the report.
- **Easy to extend.** A new kind of monitor is a new class plus one registration line in `startup()`. The existing monitors do not change.
- **Each monitor has a small job.** `CompileMonitor` only knows about compiles, `RunMonitor` only about runs.

## SOLID

| Principle | How this design follows it |
|---|---|
| **S**ingle Responsibility | Each monitor listens for one kind of event and only records it. Writing the files is left to the report package. |
| **O**pen/Closed | New events are handled by adding a monitor and registering it. The existing monitors are not edited. |
| **L**iskov Substitution | BlueJ only depends on the listener interfaces, so any class that implements one can be registered in place of another. |
| **I**nterface Segregation | Partly. `CompileListener` forces `CompileMonitor` to implement `compileWarning()`, which it leaves empty because warnings are not reported. The other listener interfaces are only implemented where they are needed. |
| **D**ependency Inversion | The monitors depend on BlueJ's listener interfaces, not on how BlueJ calls them. They only know the `EventBuffer`, not the exporters. `EventBuffer` is a concrete class, so this principle is only partly met. |

## Trade-offs

- **Limited by BlueJ.** Only events that BlueJ announces can be observed. New classes and typing are not announced, so `ClassMonitor` compares the class list every 5 seconds and `EditorMonitor` samples the editors every 5 seconds.
- **Several threads write at once.** BlueJ calls the listeners while the sampling threads also add events. The `synchronized` methods of [`EventBuffer`](API-Reference-Part-1#eventbuffer) keep this safe.
