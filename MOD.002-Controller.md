# 1. Scope

The Module Documentation (MOD) describes the architecture, the interfaces and the main features of the module. The
individual functions are tested in advance and their results are documented here. It can also serve as a programming or
integration manual for the module.

# 2. Abbreviations

**AML** Automation mark-up language is an open standard data format for storing and exchanging plant planning data.

**GUI** Graphical User Interface

**SAS** Software Architecture Specification

**SRS** System Requirements Specification

# 3. Module Requirements

## 3.1. User View

The controller module is the core of this application as it connects the GUI (MOD.001) that provides communication with
users with the AML Serializer (MOD.003) that provides the main functionality of the application. It receives HTTP Requests
via the [[REST API]] validates them and then controls the AML Serializer to generate the correct results, which it then
responds to the GUI with.

The controller module should implement the following aspects:

1. Receive and HTTP requests from from the GUI module.
2. Validate the requests.
3. Actuate the AML serializer module based on these requests.
4. Respond to request from GUI module. 

## 3.2. Requirements

The controller module takes part in fulfilling the majority of the product requirements it provides the communication of the data required to fulfill them. However those requirements also require the GUI (MOD.001) and AML Serializer (MOD.003) in order to be fully implemented. These requirements include:

- /LF10/: The application must be able to present the user with a listing of currently available cable connectors.

- /LF20/: The application shall be able to interpret a description file containing file locations and display them as a listing of cable connectors with accompanying information.

- /LF30/: The application shall be able to refresh the list of available cable connectors.

- /LF40/: The application must be able to delete a cable connector from the file system to remove it from the list of available cable connectors.

- /LF50/: The application shall be capable of receiving a search string by a user and then filter the current display list for that string. This way, the listed cable connectors can be narrowed down.

- /LF70/: The application shall be able to display the details to any cable model in a list of cables.

- /LF80/: The application shall be able to take the user input data as file and save it in a suitable location on disk.

- /LF90/: If not yet so, the application shall be able to convert a cable model to AML compliant format and export it for user download.

## 3.3. Module Context

The Controller module functions as the core of the application and thus interacts with all of the other modules in order
to control them.

It provides the GUI (MOD.001) with content for the user to view and modify. It receives requests from the GUI via the
[[REST API]] it provides and responds to these. It may receive get, modify and delete cables, as well es associated files.

Upon receiving these requests, they are validated and then passed to the AML Serializer (MOD.003), which fulfils the tasks
given by the Controller and provides it with the data and files to send back to the GUI.

The Controller module also interfaces with the Logger (MOD.004) in order to keep track of important events and give detailed
information about errors.

![Module context](https://raw.githubusercontent.com/fabianthome/TINF20C_Team2_ModellingWizardForCables/6ed62be043eed63ff1a9939bd093b8a941fd028a/PROJECT/Git/module-context.drawio.png)

# 4. Analysis


# 5. Design


# 6. Implementation


# 7. Module Tests

