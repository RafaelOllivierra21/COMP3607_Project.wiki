# Testing & Code Coverage

The project uses **JUnit 5** (`junit-jupiter` 5.10.2) for automated unit testing and **JaCoCo** (`jacoco-maven-plugin` 0.8.14) for code coverage reporting. All **27 unit tests** across **13 test classes** run headlessly via Maven without requiring a live BlueJ GUI runtime.

## How to Run the Tests

From the project root directory, run:

```bash
mvn clean test
```

Maven cleans previous build artifacts, compiles the source and test suites, executes all 27 unit tests, and generates the JaCoCo HTML coverage report at:

```text
target/site/jacoco/index.html
```

## Code Coverage Summary

* **Overall Instruction Coverage:** **95%** (2,674 of 2,786 instructions covered — exceeds the 75% requirement)
* **Overall Branch Coverage:** **84%** (155 of 184 branches covered)
* **Overall Line Coverage:** **93%** (559 of 597 lines covered)
* **Classes Analyzed:** **15 / 15 classes** (0 missed classes)

### Package Breakdown
| Package | Instruction Coverage | Branch Coverage | Line Coverage | Classes |
| :--- | :---: | :---: | :---: | :---: |
| `comp3607.telemetry` | **98%** (7 missed of 421) | **86%** (5 missed of 36) | **92%** (69 / 75) | 5 |
| `comp3607.telemetry.report` | **95%** (105 missed of 2,365) | **83%** (24 missed of 148) | **94%** (490 / 522) | 10 |
| **Total** | **95%** (112 missed of 2,786) | **84%** (29 missed of 184) | **93%** (559 / 597) | **15** |

### Excluded BlueJ Runtime Classes
Four classes are excluded from JaCoCo measurement in `pom.xml` because they act as thin wrappers around live BlueJ desktop windows, JavaFX menus, or package-private `bluej.jar` callbacks that cannot be instantiated outside the BlueJ IDE:
* `TelemetryExtension`
* `ClassMonitor`
* `EditorMonitor`
* `TelemetryMenu`

## Test Suite Breakdown (27 Tests across 13 Classes)

### Core Telemetry (`comp3607.telemetry`)
| Test Class | Tests | Target Class | What It Verifies |
| :--- | :---: | :--- | :--- |
| `EventBufferTest` | 2 | `EventBuffer` | Thread-safe event storage, timestamp/field preservation, and defensive list copying on `getEvents()`. |
| `CompileMonitorTest` | 3 | `CompileMonitor` | Recording of user-triggered `COMPILE_START`, `COMPILE_OK`, `COMPILE_FAILED`, and `COMPILE_ERROR` events. |
| `RunMonitorTest` | 1 | `RunMonitor` | Recording of `RUN` events across normal completion, exception, and terminated execution exits. |
| `ErrorCodesTest` | 3 | `ErrorCodes` | Compiler error message classification into `E01`–`E18` codes and fallback `E99` handling. |

### Reporting & Export Pipeline (`comp3607.telemetry.report`)
| Test Class | Tests | Target Class | What It Verifies |
| :--- | :---: | :--- | :--- |
| `DetailParserTest` | 4 | `DetailParser` | Parsing structured event detail strings for compile errors, runs, and method definitions. |
| `SessionAggregatorTest` | 2 | `SessionAggregator` | Session metric calculations including active vs. idle time math (2-minute gap threshold), edit counts, compile totals, and error frequencies. |
| `ReportLocationTest` | 3 | `ReportLocation` | Fallback `no_project` path/name resolution, project folder updates, and timestamped filename formatting. |
| `JsonExporterTest` | 1 | `JsonExporter` | Valid JSON schema and report output containing `student_id`, `project_name`, session metrics, and recorded events. |
| `PdfExporterTest` | 2 | `PdfExporter` | Non-empty PDF report generation and summary/chart rendering. |
| `PdfExporterPageLimitTest` | 1 | `PdfExporter` | Ensures worst-case sessions with heavy event volume stay within the 2-page PDF limit. |
| `ExportCommandTest` | 2 | `ExportCommand` | Multi-exporter execution (`JsonExporter` + `PdfExporter`) and fault isolation when one exporter throws an `IOException`. |
| `ExportRunnerTest` | 2 | `ExportRunner` | FIFO background command execution, `finish()` graceful shutdown, and thread interruption handling. |
| `AutosaveTimerTest` | 1 | `AutosaveTimer` | Periodic autosave thread lifecycle and clean termination upon thread interruption. |

## Demo Video

* **YouTube Link:** *(To be added)* — covers scope and team roles, executing `mvn clean test` (all 27 tests passing), walking through `SessionAggregatorTest`, `JsonExporterTest`, and `PdfExporterPageLimitTest`, inspecting the JaCoCo coverage report in `target/site/jacoco/index.html`, and demonstrating the three BlueJ use cases.