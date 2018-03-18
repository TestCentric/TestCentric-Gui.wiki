## File Menu

<!---#### New Project...
Closes any open project, prompting the user to save it if it has been changed and then opens a
FileSave dialog to allow selecting the name and location of the new project.

#### Open Project...
Closes any open project, prompting the user to save it if it has been changed and then opens a
FileOpen dialog to allow selecting the name and location of an assembly or a test project.--->

#### Open...
Closes any open files and then displays a FileOpen dialog to allow selecting the name and location
of an assembly or supported project file.

#### Close
Closes any open files.
<!---Closes any open project, prompting the user to save it if it has been changed.--->

#### Add Test File...
Displays a FileOpen dialog to allow selecting the name and location of an assembly or
supported project file, which is then added to the currently open file set.

<!---#### Save
Saves the currently open project. Opens the Save As dialog if this is the first time the project
is being saved.

#### Save As...
Opens a FileSave dialog to allow specifying the name and location to which the project
should be saved.

#### Reload Project
Completely reloads the current project by closing and re-opening it.--->

#### Reload Tests
Reloads the tests, merging any changes into the tree.

#### Select Runtime
Displays a list of runtime versions you may select in order to reload
the tests using that runtime. This submenu is only present if you have
more than one runtime version available.

#### Recent Files...
Displays a list of recently opened projects and assemblies from which the user is able to select one for opening.

#### Exit
Closes and exits the application. If a test is running, the user is given the opportunity to
cancel it and or to allow it to continue.
<!---If the open project has any pending changes, the user
is given the opportunity to save it--->

## View Menu

#### Full Gui
Displays the complete gui - as in prior versions of NUnit. This includes the
   errors and failures and other tabs and the progress bar.
   
#### Mini Gui
Switches the display to the mini-gui, which consists of the tree display only.

#### Tree
Displays the Tree submenu.

 * **Show Checkboxes**

   Turns the display of checkboxes in the tree on or off. The checkboxes may
   be used to select multiple tests for running.
   
 * **Expand**

   Expands the currently selected tree node.

 * **Collapse**

   Collapses the currently selected tree node.

 * **Expand All**

   Expands all nodes of the tree.

 * **Collapse All**

   Collapses all nodes in the tree to the root.

 * **Hide Tests**

   Collapses all fixture nodes, hiding the test cases.

### GUI Font
Displays a submenu that allows changing the general font used by the GUI.

 * **Increase**

   Increases the size of the font.

 * **Decrease**

   Decreases the size of the font.

 * **Change...**

   Displays the Font Change dialog.

 * **Restore**

   Restores the default font.

#### Fixed Font
Displays a submenu that allows changing the fixed font used to display
console output from the tests.

 * **Increase**

   Increases the size of the fixed font.</p>

 * **Decrease**

   Decreases the size of the fixed font.

 * **Restore**

   Restores the default fixed font.

<!---<h4>Assembly Details...</h4>
<p>Displays information about loaded test assemblies.</p>--->

#### Status Bar
Displays or hides the status bar.

<!---<hr><h3>Project Menu</h3><hr>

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
<p>Opens the <a href="projectEditor.html">Project Editor</a>.</p>--->

## Test Menu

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

## Tools Menu

#### Project Editor...
Opens the NUnit project editor or an alternate editor configured by the user.

<!---<h4>Test Assemblies...</h4>
<p>Displays information about loaded test assemblies.</p>

<h4>Save Results as XML...</h4>--->
#### Save Test Results...
Opens a FileSave Dialog for saving the test results as an nunit3-formatted XML file.

<!---<h4>Exception Details...</h4>
<p>Displays detailed information about the last exception.</p>

<h4>Open Log Directory...</h4>
<p>Opens the directory containing logs.--->

#### Extensions...
Displays the [[Extensions Dialog]].

#### Settings...
Displays the [[Settings Dialog]].

## Help Menu

#### TestCentric Help
Displays the TestCentric documentation.

#### NUnit Help
Displays the NUnit documentation.

#### About TestCentric...
Displays info about your version of TestCentric.

