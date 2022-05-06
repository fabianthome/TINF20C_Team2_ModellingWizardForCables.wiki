### Table of contents

- [1. Scope](#1-scope)
- [2. Abbreviations](#2-abbreviations)
- [3. Module Requirements](#3-module-requirements)
    * [3.1. User View](#31-user-view)
    * [3.2. Requirements](#32-requirements)
    * [3.3. Module Context](#33-module-context)
- [4. Analysis](#4-analysis)
- [5. Design](#5-design)
    * [5.1. Risks](#51-risks)
- [6. Implementation](#6-implementation)
- [7. Module Tests](#7-module-tests)

# 1. Scope

The Module Documentation (MOD) describes the architecture, the interfaces and the main features of the module. The
individual functions are tested in advance and their results are documented here. It can also serve as a programming or
integration manual for the module.

# 2. Abbreviations

**API** Application Programming Interface

**IO** Input/Output

**SAS** Software Architecture Specification

**SRS** System Requirements Specification

# 3. Module Requirements

## 3.1. User View

The logger module is a non-essential module to log important events, warnings and error messages. It provides methods to
other modules that these can call to log information.

The logger module should implement the following aspects:

1. Log events, warnings and error messages.
2. Print logs to the console and logfiles.
3. Provide a logging interface for other modules.

## 3.2. Requirements

The logger module is related to the requirements described in /NF40/, which states that the software should be
maintainable, which requires the usage of logs to deal with unexpected errors.

## 3.3. Module Context

The logger module interacts with most of the other modules. The provided methods are called by these every time an error
occurs, a warning is to be given or an important event arises.

The modules that interface with the logger module are responsible for providing the logger with the information to log.

![Module context](https://raw.githubusercontent.com/fabianthome/TINF20C_Team2_ModellingWizardForCables/6ed62be043eed63ff1a9939bd093b8a941fd028a/PROJECT/Git/module-context.drawio.png)

# 4. Analysis

This module deals with warnings, error messages and logging events within the application. The logger add the time of
occurrence to the information provided by other modules. The logger should write individual log files for each
execution. These logfiles should be available for the users and therefore be stored locally.

# 5. Design

The logger module provides an interface for other modules to write log messages. These consist of four methods that
represent the severity of the event that is to be logged.

| Level of severity / method name | Description                                                                       |
|---------------------------------|-----------------------------------------------------------------------------------|
| Info                            | An important event occurred without problems.                                     |
| Warn                            | A minor problem has occurred and thus a task may have been completed incorrectly. |
| Error                           | An issue prevented a task from being completed successfully.                      |
| Fatal                           | An issue has caused the application to stop functioning.                          |

These four methods take a message of type string as an argument. When logging this message, the date, time and
respective level of severity is prepended to the message before it is written to the Console and logfile.

For each time the application is launched, a new logfile is created with the current date and time being part the
filename and `.log` being the file extension.

## 5.1. Risks

The logger module uses the File API built in C#. Writing files on the system the application is running enables the
potential for directory traversal attacks. For this reason the filepath for the logfiles should be fully encapsulated
from users.

In order to write to log files, the application must have permission to access these files, which may be prevented by
the operating system. In this case, the application can only write logs to the console.

# 6. Implementation

The logger module is implemented in the static `Logger` class. It provides the methods `Info`,`Warn`,`Error` and `Fatal`
to other modules, which take a message of type string as argument. Each of these methods pass the message as well as
level of severity to the private `Log` method. This method prepends the current date, time and level of severity to the
message and then writes it to the Console and logfile.

In order to write to logfiles, the logger uses the builtin StreamWriter class. For each time a message gets logged, a
new StreamWriter instance is created, written to and disposed off. This way, the logfile is only opened by the
application for the exact moment, the file is being written to. This way, the data written to the file is not lost in
case the application crashes.

# 7. Module Tests

Logger functionality is not implemented nor required yet. Tests are postponed.
