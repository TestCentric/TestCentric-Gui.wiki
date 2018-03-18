## PAGE UNDER CONSTRUCTION

### File Menu</h3><hr>

#### New Project...
Closes any open project, prompting the user to save it if it has been changed and then opens a
FileSave dialog to allow selecting the name and location of the new project.

#### Open Project...
Closes any open project, prompting the user to save it if it has been changed and then opens a
FileOpen dialog to allow selecting the name and location of an assembly, a test project or (if
Visual Studio support is enabled) a Visual Studio project.

#### Close
Closes any open project, prompting the user to save it if it has been changed.


#### Save
Saves the currently open project. Opens the Save As dialog if this is the first time the project
is being saved.

#### Save As...
Opens a FileSave dialog to allow specifying the name and location to which the project
should be saved.

#### Reload Project
Completely reloads the current project by closing and re-opening it.

#### Reload Tests
Reloads the tests, merging any changes into the tree.

#### Select Runtime
Displays a list of runtime versions you may select in order to reload
the tests using that runtime. This submenu is only present if you have
more than one runtime version available.

#### Recent Projects...
Displays a list of recently opened projects and assemblies from which the user is able to select one for opening.

#### Exit
Closes and exits the application. If a test is running, the user is given the opportunity to
cancel it and or to allow it to continue. If the open project has any pending changes, the user
is given the opportunity to save it.

### View Menu

#### Full Gui
Displays the complete gui - as in prior versions of NUnit. This includes the
   errors and failures and other tabs and the progress bar.
   
#### Mini Gui
Switches the display to the mini-gui, which consists of the tree display only.

#### Result Tabs
Displays a submenu that allows showing or hiding the tabs on the right hand side of the display.


 * Errors &amp; Failures, Tests Not Run, etc.

   Selects the individual tabs to display.

#### Tree
Displays the Tree submenu.

 * **Show Checkboxes**

   Turns the display of checkboxes in the tree on or off. The checkboxes may
   be used to select multiple tests for running.
   
 * **Expand**

   Expands the currently selected tree node.

<h5>Collapse</h5>
<p>Collapses the currently selected tree node.</p>

<h5>Expand All</h5>
<p>Expands all nodes of the tree.</p>

<h5>Collapse All</h5>
<p>Collapses all nodes in the tree to the root.</p>

<h5>Hide Tests</h5>
<p>Collapses all fixture nodes, hiding the test cases.</p>

<h5>Properties...</h5>
<p>Displays the Properties Dialog for the currently selected test.</p>
</blockquote>

<h4>GUI Font</h4>
<p>Displays a submenu that allows changing the general font used by NUnit.</p>

<blockquote>
<h5>Increase</h5>
<p>Increases the size of the font.</p>

<h5>Decrease</h5>
<p>Decreases the size of the font.</p>

<h5>Change...</h5>
<p>Displays the Font Change dialog.</p>

<h5>Restore</h5>
<p>Restores the default font.</p>
</blockquote>

<h4>Fixed Font</h4>
<p>Displays a submenu that allows changing the fixed font used to display
console output from the tests.</p>

<blockquote>
<h5>Increase</h5>
<p>Increases the size of the fixed font.</p>

<h5>Decrease</h5>
<p>Decreases the size of the fixed font.</p>

<h5>Restore</h5>
<p>Restores the default fixed font.</p>
</blockquote>

<h4>Assembly Details...</h4>
<p>Displays information about loaded test assemblies.</p>

<h4>Status Bar</h4>
<p>Displays or hides the status bar.</p>

<hr><h3>Project Menu</h3><hr>

<h4>Configurations</h4>
<p>Displays a submenu allowing selecting, adding or editing a configuration.

<blockquote>
<h5>Debug, Release, etc.</h5>
<p>Loads the specified configuration for testing.</p>

<h5>Add...</h5>
<p>Opens the Add Configuration Dialog, which allows entry of the name of the new
configuration and specifying an existing configuration to use as a template.</p>

<h5>Edit...</h5>
<p>Opens the <a href="configEditor.html">Configuration Editor</a>.</p>
</blockquote>

<h4>Add Assembly...</h4>
<p>Displays a FileOpen dialog to allow selecting an assembly to be added to the active
configuration of the currently open project.</p>

<h4>Add VS Project...</h4>
<p>Only available if Visual Studio Support is enabled. Displays a FileOpen dialog to allows
selecting a Visual Studio project to be added to the currently open project. Entries are added
for each configuration specified in the VS project, creating new configurations in the test
project if necessary.</p>

<h4>Edit...</h4>
<p>Opens the <a href="projectEditor.html">Project Editor</a>.</p>

<hr><h3>Test Menu</h3><hr>

<h4>Run All</h4>
<p>Runs all the tests.</p>

<h4>Run Selected</h4>
<p>Runs the test or tests that are selected in the tree. If checkboxes are visible,
any checked tests are run by preference. This is the same function provided by
the Run button.</p>

<h4>Run Failed</h4>
<p>Runs only the tests that failed on the previous run.</p>

<h4>Stop Run</h4>
<p>Stops the test run. This is the same function provided by the Stop button.</p>

<hr><h3>Tools Menu</h3><hr>

<h4>Test Assemblies...</h4>
<p>Displays information about loaded test assemblies.</p>

<h4>Save Results as XML...</h4>
<p>Opens a FileSave Dialog for saving the test results as an XML file.</p>

<h4>Exception Details...</h4>
<p>Displays detailed information about the last exception.</p>

<h4>Open Log Directory...</h4>
<p>Opens the directory containing logs.</p>

<h4>Settings...</h4>
<p>Displays the <a href="settingsDialog.html">Settings Dialog</a>.</p>

<h4>Addins...</h4>
<p>Displays the <a href="addinsDialog.html">Addins Dialog</a>.</p>

<hr><h3>Help Menu</h3><hr>

<h4>NUnit Help</h4>
<p>Displays the NUnit documentation, if installed. Otherwise, attempts to 
connect to the NUnit web site.</p>

<h4>About NUnit...</h4>
<p>Displays info about your version of NUnit and a link to the nunit.org site.</p>

