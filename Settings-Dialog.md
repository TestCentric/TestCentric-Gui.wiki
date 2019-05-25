## PAGE UNDER CONSTRUCTION - CHECK BACK LATER

The Settings Dialog is displayed using the Tools | Settings menu item and allows the user to
control some aspects of TestCentric's operation.

<!-- Gui Settings - General -->

<hr><h3>Gui Settings - General</h3><hr>

<img src="/TestCentric/testcentric-gui/wiki/images/generalSettings.png">

### Gui Display

#### Full Gui
Displays the complete gui - as in prior versions of NUnit. This includes the
test result tabs and the progress bar.

#### Mini Gui
Switches the display to the mini-gui, which consists of the tree display only.

### Recent Files

The **List ... files in menu** TextBox allows the user to choose the number
of entries to display in the recent files list.

Normally, NUnit checks that project files still exist before
displaying them in the recent files list. This can cause long delays if the
file is on a network connection that is no longer available. Unchecking
**Check that files exist before listing** will avoid this delay, so
long as the missing file is not actually selected.

If **Load most recent project at startup** is checked, the GUI will load the
last file opened unless it is run with a specific filename or with the
`/noload` parameter.

<!-- Gui Settings - Tree Display -->

<hr><h3>Gui Settings - Tree Display</h3><hr>

<img src="/TestCentric/testcentric-gui/wiki/images/treeDisplaySettings.png">

### Tree View

The **Initial Display** list box allows selecting the degree of expansion of the tree when tests are loaded:
<blockquote>
<p><b>Auto</b> - selects a setting based on the space available for the tree display.</p>
<p><b>Expand</b> - expands all tests</p>
<p><b>Collapse</b> - collapses all tests</p>
<p><b>Hide Tests</b> - expands all suites except for the fixtures themselves.</p>
</blockquote>

<p>NUnit provides four sets of <b>Tree Images</b>, which are used to mark tests in
the gui as passing, failing, etc. Use the list box to select the preferred set.
A preview of the selected set is displayed.

<p>If <b>Clear results when reloading</b> is checked, an automatic or manual reload will reinitialize all
test nodes in the tree (grey display) - if it is not checked, result information for tests that do
not seem to have changed will be retained.</p>

<p>If <b>Save visual state of each project</b> is checked, NUnit saves the state of the tree
and restores it when the project is next opened. The information saved includes which
branches of the tree are expanded, the selected node, any checked nodes and any
category selection.

<p>If <b>Show Checkboxes</b> is checked, the tree includes checkboxes, which may
   be used to select multiple tests for running. This setting is also available
   in the <b>View | Tree</b> menu.</p>

<!-- Gui Settings - Text Output -->

<hr style="clear: both"><h3>Gui Settings - Text Output</h3><hr>

<img src="/TestCentric/testcentric-gui/wiki/images/textOutputSettings.png">

<h4>Test Case Labels</h4>

<p>Select <b>On</b> to precede text in the output window with the name
of the test that produced it. Select <b>All</b> to display a label for
every test case, even those that produce no output.</p>

<!-- Gui Settings - Assembly Reload -->

<hr style="clear: both"><h3>Gui Settings - Assembly Reload</h3><hr>

<img src="/TestCentric/testcentric-gui/wiki/images/assemblyReloadSettings.png">

<h3>Assembly Reload</h3>

<p>If <b>Reload before each test run</b> is checked, a reload will occur whenever the run button is
pressed whether the assemblies appear to have changed or not.</p>

<p>If <b>Reload when test assembly changes</b> is checked, assemblies are watched for any change and
an automatic reload is initiated. This item is disabled on Windows 98 or ME.</p>

<p>If <b>Re-run last tests run</b> is checked, tests are re-run whenever a Reload
   takes place.</p>

<!-- Engine Settings - Advanced -->

<hr style="clear: both"><h3>Engine Settings - Advanced</h3><hr>

<img src="/TestCentric/testcentric-gui/wiki/images/advancedSettings.png">

<h3>Shadow Copy</h3>

<p>NUnit normally uses .Net shadow-copying in order to allow you to edit
and recompile assemblies while it is running. Uncheck this box to disable
shadow-copy only if you have a particular problem that requires it.</p>

<p><b>Note:</b> If you are tempted to disable shadow copy in order to access
files in the same directory as your assembly, you should be aware that there
are alternatives. Consider using the Assembly.Codebase property rather than
Assembly.Location.

<h3>Principal Policy</h3>

<p>Because NUnit access current thread's <b>Principal</b> before running tests,
it is not possible to effectively call <b>SetPrincipalPolicy()</b> in a test or
in the system being tested.

<p>To remedy this problem, NUnit can call<b>SetPrincipalPolicy()</b> on your
   behalf. If <b>Set Principal Policy...</b> is checked, NUnit will call it
   using the <b>PrincipalPolicy</b> type selected in the list when it sets up
   each test <b>AppDomain</b>
