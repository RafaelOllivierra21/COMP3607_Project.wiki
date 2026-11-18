<html>
<body>
<!--StartFragment--><h1 dir="ltr">Setup and How to Run</h1>

<p dir="ltr">This page goes from a fresh computer to a working plugin inside BlueJ, then shows how to use it, run the tests and fix the common problems. Every step was tested on Windows 11 with BlueJ 6.0.1.</p>

<h2 dir="ltr">1. What you need</h2>

<div dir="ltr">
Tool | Version we used | Why
-- | -- | --
Java JDK | 21 or newer (we tested 21 and 25) | Builds the plugin. The code is compiled for Java 21, the same version BlueJ 6 runs on
Apache Maven | 3.9 or newer | Builds the jar, runs the tests and makes the coverage report
BlueJ | 6.0.1 | The editor the plugin runs inside
Git | any recent version | Downloads the code

</div><!--EndFragment-->
</body>
</html>Setup and How to Run

This page goes from a fresh computer to a working plugin inside BlueJ, then shows how to use it, run the tests and fix the common problems. Every step was tested on Windows 11 with BlueJ 6.0.1.

1. What you need
Tool	Version we used	Why
Java JDK	21 or newer (we tested 21 and 25)	Builds the plugin. The code is compiled for Java 21, the same version BlueJ 6 runs on
Apache Maven	3.9 or newer	Builds the jar, runs the tests and makes the coverage report
BlueJ	6.0.1	The editor the plugin runs inside
Git	any recent version	Downloads the code

Check Java and Maven are installed by running these in a terminal (PowerShell on Windows):

java -version
mvn -version

Both should print a version number. If mvn is not found, install Maven and add its bin folder to your PATH.

2. Get the code
git clone https://github.com/RafaelOllivierra21/COMP3607_Project.git
cd COMP3607_Project
3. Copy BlueJ's jar into the project

The plugin is built against BlueJ's extensions API, which is inside BlueJ's own bluej.jar. It is not on Maven Central, so it has to be copied into a lib folder in the project. The lib folder is ignored by Git, so you need to do this once on every computer.

On Windows, with BlueJ installed in the default place:

mkdir lib
Copy-Item "C:\Program Files\BlueJ\lib\bluej.jar" lib\

If BlueJ is installed somewhere else, copy bluej.jar from the lib folder of your BlueJ install. The file must end up at COMP3607_Project\lib\bluej.jar.

4. Build the plugin
mvn clean package

This compiles the code, runs all the unit tests and builds the plugin. It should end with BUILD SUCCESS. The plugin is saved as:

target\bluej-telemetry-1.0.jar

This jar already has the two libraries the plugin needs inside it (Gson for JSON and OpenPDF for PDF), so it is the only file you need to install.

You can ignore these warnings during the build. They do not stop the plugin from working:

'dependencies.dependency.systemPath' ... should not point at files within the project directory comes from loading bluej.jar from the lib folder.
unknown enum constant threadchecker.Tag... comes from annotations inside BlueJ's own jar.
define 1 overlapping resource: META-INF/MANIFEST.MF comes from packing the libraries into one jar.
5. Install it in BlueJ
Close BlueJ completely (Project then Quit). BlueJ only loads extensions when it starts, and Windows will not let you replace the jar while BlueJ has it open.
Copy the jar into your BlueJ user extensions folder:
Copy-Item target\bluej-telemetry-1.0.jar "$env:USERPROFILE\bluej\extensions2\" -Force

If the extensions2 folder does not exist yet, create it first with mkdir "$env:USERPROFILE\bluej\extensions2".

Start BlueJ.

Installing for one project only. If you cannot write to your user folder (for example on a lab machine), make a folder called extensions2 inside a BlueJ project folder and put the jar there. The plugin then only loads when that project is open.

6. Check it loaded

Any of these shows the plugin is running:

The Tools menu has an item called Export telemetry report.
Help then Installed Extensions lists BlueJ Telemetry, version 1.0.
BlueJ's debug log has the line [Telemetry] plugin started. On Windows the log is at %USERPROFILE%\bluej\bluej-debuglog.txt. You can watch the last lines with:
Get-Content "$env:USERPROFILE\bluej\bluej-debuglog.txt" -Tail 20
7. Use it

Open or create a BlueJ project and work as normal. The plugin records in the background and saves its reports in three ways:

When	How	Files saved
Any time you want	Tools then Export telemetry report. A small message shows the file names and folder	<Project>_snapshot_<date>_<time>.json and .pdf
Every 60 seconds	Automatic backup in case BlueJ crashes. The same file is overwritten each time	<Project>_autosave.json
When BlueJ closes	Automatic final report for the whole session. Close BlueJ with Project then Quit	<Project>_final_<date>_<time>.json and .pdf

Where the files go. Straight into the folder of the BlueJ project you have open, for example Documents\MyProject\MyProject_final_2026-11-18_14-05-37.pdf. Every file name starts with the project name and ends with the date and time, so each session gets its own files and nothing is overwritten except the autosave. If BlueJ is started with no project open, reports go to a BlueJTelemetry folder in your home folder and start with no_project.

What is in the reports. See the Home page for every event that is recorded and the Design page for the JSON keys and the PDF layout. In short, the PDF has the session times, active and idle time, edits per active minute, compile success rate, a table and bar chart of compile errors by code, a table of program runs and a timeline of class and method creation. The JSON has the same totals plus every event with its time.

One session per BlueJ run. The plugin treats everything from starting BlueJ to closing it as one session. If you want separate reports for two projects, close BlueJ and start it again between them.

8. Try the demo use cases

The [demo folder](https://github.com/RafaelOllivierra21/COMP3607_Project/tree/main/demo) has the three use cases from our demo video (fully correct, partially correct and completely incorrect). Each has the code to paste into BlueJ and a STEPS file that says exactly what to click and what the report should show, so you can repeat them and compare your reports with ours.

9. Run the tests, coverage report and JavaDoc

These do not need BlueJ to be open.

mvn clean test

Runs every unit test. The coverage report is then at target\site\jacoco\index.html. See the Testing page for what each test checks.

mvn clean javadoc:javadoc

Builds the API documentation from the JavaDoc comments. Open target\reports\apidocs\index.html in a browser. The API Reference page has the same information.

10. Troubleshooting
Problem	Cause and fix
Build fails with ...lib\bluej.jar not found or package bluej.extensions2 does not exist	bluej.jar was not copied into the lib folder. Do step 3
mvn is not recognised	Maven is not installed or its bin folder is not on your PATH
Tests crash with Unsupported class file major version	An old JaCoCo version on a new JDK. Pull the latest code, which uses JaCoCo 0.8.14 and works with JDK 21 to 25
No Export telemetry report item in the Tools menu	BlueJ was open when you copied the jar, or the jar is in the wrong folder. Quit BlueJ, check the jar is in %USERPROFILE%\bluej\extensions2, then start BlueJ again and check the debug log for [Telemetry] plugin started
Copy-Item says the file is being used by another process	BlueJ is still running. Quit it fully and check it is gone from the taskbar
Can't find the reports	They are in the open project's own folder, not in BlueJ's folder. The message from Export telemetry report shows the exact path
A report has events from two projects	Both were opened in the same BlueJ run. Restart BlueJ between projects
A new class does not show as "Class created" in the timeline	The plugin checks for new classes every 5 seconds and needs one check of the project first. Wait about 10 seconds after opening or creating a project before adding classes
Constructor runs show as unknown	BlueJ does not give a method name for constructors and some exception runs. This is a limit of the BlueJ API
Some files in demo show red errors in an IDE	They have mistakes on purpose for the demo. Maven never builds the demo folder, so the plugin is not affected