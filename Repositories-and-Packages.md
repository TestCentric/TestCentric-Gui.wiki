# Repositories and Packages

The TestCentric Project provides a number repositories and associated packages. The GUI Runner package includes everything needed to run tests. We use separate dependent packages to provide separation of concerns and facilitate their use in other applications.

For further information, see [[Latest Package Versions]] and [[Package Dependencies]].

| Repository                | Packages                                        | Type       | Notes   |
| ------------------------- | ----------------------------------------------- | :--------: | :-----: |
| TestCentric.Cake.Recipe   | TestCentric.Cake.Recipe                         | NuGet      | Used to build all packages
| TestCentricRunner         | TestCentric.GuiRunner                           | NuGet      |
|                           | testcentric-gui-runner                          | Chocolatey |
|                           | TestCentric.Engine                              | NuGet      |
|                           | TestCentric.Engine.Api                          | NuGet      |
| TestCentric.Agent.Core    | TestCentric.Agent.Core                          | NuGet      | Used by all our agents
| TestCentric.Extensibility | TestCentric.Extensibility                       | NuGet      | Our extensibility algorithm
|                           | TestCentric.Extensibility.Api                   | NuGet      | API for use by extension authors
| TestCentric.Metadata      | TestCentric.Metadata                            | NuGet      | 
| TestCentric.InternalTrace | TestCentric.InternalTrace                       | NuGet      |
| net462-pluggable-agent    | TestCentric.Extension.Net462PluggableAgent      | NuGet      | Agent bundled with GUI
|                           | testcentric-extension-net462-pluggable-agent    | Chocolatey |   "
| net80-pluggable-agent     | TestCentric.Extension.Net80PluggableAgent       | NuGet      |   "
|                           | testcentric-extension-net80-pluggable-agent     | Chocolatey |   "
| net60-pluggable-agent     | TestCentric.Extension.Net60PluggableAgent       | NuGet      |   "
|                           | testcentric-extension-net60-pluggable-agent     | Chocolatey |   "
| net70-pluggable-agent     | TestCentric.Extension.Net70PluggableAgent       | NuGet      |
|                           | testcentric-extension-net70-pluggable-agent     | Chocolatey |
| net50-pluggable-agent     | TestCentric.Extension.Net50PluggableAgent       | NuGet      |
|                           | testcentric-extension-net50-pluggable-agent     | Chocolatey |
| netcore31-pluggable-agent | TestCentric.Extension-NetCore31PluggableAgent   | NuGet      |
|                           | testcentric-extension-netcore31-pluggable-agent | Chocolatey |
| netcore21-pluggable-agent | TestCentric.Extension-NetCore21PluggableAgent   | NuGet      |
|                           | testcentric-extension-netcore21-pluggable-agent | Chocolatey |
| net40-pluggable-agent     | TestCentric.Extension.Net40PluggableAgent       | NuGet      |
|                           | testcentric-extension-net40-pluggable-agent     | Chocolatey |
| net20-pluggable-agent     | TestCentric.Extension.Net20PluggableAgent       | NuGet      |
|                           | testcentric-extension-net20-pluggable-agent     | Chocolatey |
