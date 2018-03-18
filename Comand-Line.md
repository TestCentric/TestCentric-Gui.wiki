If **TestCentric** is started without any file specified, it automatically loads the most recently loaded assembly. Alternatively, you may specify one or more test files, which may be assemblies or supported project types. The types of projects allowed depends on the project loader extensions that are installed. Without any extensions installed, only assemblies (`.dll` or `.exe`) are permitted.

### Options Supported

Option        | Action
--------------|--------
--noload      | Suppresses loading of the most recent assembly.
--run         | Run the loaded tests immediately after startup.
--trace=LEVEL | Set internal trace level. Valid values are Off, Error, Warning, Info or Debug. Verbose is a synonym for Debug.
--help        | Display help informatoion listing the options.
