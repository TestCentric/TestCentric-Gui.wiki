## PAGE UNDER CONSTRUCTION - CHECK BACK LATER

The Extensions Dialog is displayed using the Tools | Extensions menu item on the main
menu. It lists all extension points present in the NUnit engine together with any
extensions that have been found and loaded.

<img src="/TestCentric/testcentric-gui/wiki/images/extensionsDialog.png">

### Extension Points

This section lists all the extension points present in the engine, which may or may
not have extenions installed. The list shows the unique `path`, which identifies
each extension.

#### Description
The description of the currently selected extension point in the list, indicating
its general purpose.

### Installed Extensions

This section lists all extensions currently installed at the selected extension point
in the first list. The name of the extension is usually the full name of the class that
implements it, but may be different in certain cases. The status of an extension may be
any of the following:
* **Unknown**
* **Enabled**
* **Disabled**
* **Loaded**
* **Error**

#### Description

#### Properties
<h3>Addin</h3>

<p>This column lists the name of the addin, as defined by its author.

<h3>Status</h3>

<p>This column shows the status of each addin. Possible values are
<ul>
<li>Unknown
<li>Enabled
<li>Disabled
<li>Loaded
<li>Error
</ul>

<h3>Description</h3>

<p>If the author of an addin has provided a description, it is
shown here when the addin is selected.

<h3>Message</h3>

<p>If the addin failed to load, its status will be shown as Error
and any error message displayed here when that addin is selected.

