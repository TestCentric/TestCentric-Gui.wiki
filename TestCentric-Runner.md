# PAGE UNDER CONSTRUCTION

## Main Window

The **TestCentric** Runner shows the tests in an tree display on the left of the main window and provides a visual indication of the success or failure of the tests. It allows you to selectively run single tests or suites and reloads automatically as you modify and re-compile your code. The following is a screenshot of the runner after running the tests in a sample assembly.

[[images/testcentric.png]]

In this example, there were a total of 31 test cases, of which 21 were run.

### Tree Display

The test tree uses both colors and symbols to indicate the test status, as follows:

Symbol | Test Status
-------|------------
[[images/Success.png]] | Passed
[[images/Failure.png]] | Error or Failure
[[images/Ignored.png]] | Warning or Ignored
[[images/Skipped.png]] | Skipped
[[images/Inconclusive.png]] | Inconclusive

**Note:** Tests marked with the `IgnoreAttribtute` are shown in yellow immediately upon loading. Similarly, non-runnable tests (e.g.: wrong argument type) are shown in red immediately, without waiting for the user to press Run.

### Progress Bar

The progress bar shows the progress of the test. It is colored according to the "worst" result obtained: red if there were any failures, yellow if some tests were ignored and green for success.

### Result Summary
At the end of the test run, a summary of the results is displayed immediately below the progress bar. If the result information does not fit in the space available, hovering over it shows the full information.

### Result Tabs

The tabs along the bottom of the display show the results of running a test. The **Errors and Failures** tab displays the error message and stack trace for both unexpected exceptions and assertion failures. Beginning with NUnit 2.5, source code for each stack location can be displayed in this tab - as is seen above - provided that the program was compiled with debug information.

The **Tests Not Run** tab provides a list of all tests that were selected for running but were not run, together with the reason.

The **Text Output** tab displays text output from the tests, potentially including console output, trace output and log output. The default display provides a single tab, but additional tabs may be created by the user to hold specific kinds of output. For more information on creating new tabs, see the documentation for the <a href="settingsDialog.html">Settings Dialog</a>.

## Mini-Gui

<img align="left" src="/TestCentric/testcentric-gui/wiki/images/minigui.png"/>

Since the release of NUnit 2.4, an alternate "mini-gui" is also available. It may be selected from the View menu. In the following screenshot, the mini gui window has been positioned next to the Visual Studio IDE so that both windows can be seen.
