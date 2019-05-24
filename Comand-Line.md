**TestCentric** is invoked from the command line as follows:

```
TESTCENTRIC [inputfiles] [options]
```

For example,

```
TESTCENTRIC mytests.dll
TESTCENTRIC onetest.dll anothertest.dll --run
TESTCENTRIC myproject.nunit
```

If **TestCentric** is started without any files specified, it automatically loads the most recently loaded test file. Alternatively, you may specify one or more assemblies or supported project types. 

**NOTE:** The types of projects supported depends on the project loader extensions that are installed. Without any extensions installed, only assemblies (`.dll` or `.exe`) are permitted.

### Options Supported

Option        | Action
--------------|--------
--noload      | Suppress loading of the most recent test file.
--run         | Automatically run the loaded tests.
--trace=LEVEL | Set internal trace level. Valid values are Off, Error, Warning, Info or Debug. Verbose is a synonym for Debug.
--help        | Display the help message and exit.
