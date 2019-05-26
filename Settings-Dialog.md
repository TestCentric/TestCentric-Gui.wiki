## PAGE UNDER CONSTRUCTION - CHECK BACK LATER

The Settings Dialog is displayed using the Tools | Settings menu item and allows the user to
control some aspects of TestCentric's operation.

<!-- Gui Settings - General -->

<hr><h2>Gui Settings - General</h2><hr>

<img src="/TestCentric/testcentric-gui/wiki/images/generalSettings.png">

### Gui Display

#### Full Gui
Displays the complete gui - as in prior versions of NUnit. This includes the
test result tabs and the progress bar.

#### Mini Gui
Switches the display to the mini-gui, which consists of the tree display only.

### Recent Files

#### List ... files in menu
This is an UpDown Counter, which allows the user to choose the maximum number
of entries to be shown in the recent files list.

#### Check that files exist before listing
Normally, TestCentric checks that files still exist before
displaying them in the recent files list. This can cause long delays if the
file is on a network connection that is no longer available. Unchecking
this box will avoid the delay, so long as the missing file is not actually selected.

#### Load most recent project at startup
If this is checked, the GUI will load the
last file opened unless it is run with a specific filename or with the
`/noload` parameter.

<!-- Gui Settings - Tree Display -->

<hr><h2>Gui Settings - Tree Display</h2><hr>

<img src="/TestCentric/testcentric-gui/wiki/images/treeDisplaySettings.png">

### Tree View

#### Initial Display
This list box allows selecting the degree of expansion of the tree when tests are first loaded:
* **Auto** - selects a setting based on the space available for the tree display.
* **Expand** - expands all tests.
* **Collapse** - collapses all tests.
* **Hide Tests** - expands all suites except for the fixtures themselves.

#### Tree Images
TestCentric provides four sets of <b>Tree Images</b>, which are used to mark tests in
the gui as passing, failing, etc. Use the list box to select the preferred set.
A preview of the selected set is displayed.

#### Clear results when reloading
If this is checked, an automatic or manual reload will reinitialize all
test nodes in the tree (grey display) - if it is not checked, result information for tests that do
not seem to have changed will be retained.

#### Save visual state of each project
If this is checked, TestCentric saves the state of the tree
and restores it when the project is next opened. The information saved includes which
branches of the tree are expanded, the selected node, any checked nodes and any
category selection.

#### Display a checkbox next to each tree item
If this is checked, the tree includes checkboxes, which may
be used to select multiple tests for running. This setting is also available
in the **View | Tree** menu.

<!-- Gui Settings - Text Output -->

<hr><h2>Gui Settings - Text Output</h2><hr>

<img src="/TestCentric/testcentric-gui/wiki/images/textOutputSettings.png">

### Test Case Labels

The selected setting controls the display of labels for each test in the output window.
* **On** - All text in the output window is preceded with the name
of the test that produced it. If tests running in parallel produce output, the label is
redisplayed as often as necessary.
* **Before** - Displays a label for every test case when it begins, irrespective of whether
any output is produced. In case any output __is__ produced, the label is repeated as
necessary, just as for the `On` setting.
* **Off** - No labels are displayed with the text output.

<!-- Gui Settings - Assembly Reload -->

<hr><h2>Gui Settings - Assembly Reload</h2><hr>

<img src="/TestCentric/testcentric-gui/wiki/images/assemblyReloadSettings.png">

### Assembly Reload

If <b>Reload before each test run</b> is checked, a reload will occur whenever the run button is
pressed whether the assemblies appear to have changed or not.</p>

<p>If <b>Reload when test assembly changes</b> is checked, assemblies are watched for any change and
an automatic reload is initiated. This item is disabled on Windows 98 or ME.</p>

<p>If <b>Re-run last tests run</b> is checked, tests are re-run whenever a Reload
   takes place.</p>

<!-- Engine Settings - Advanced -->

<hr><h2>Engine Settings - Advanced</h2><hr>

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
