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


## 3.3. Module Context

![Module context](https://raw.githubusercontent.com/fabianthome/TINF20C_Team2_ModellingWizardForCables/6ed62be043eed63ff1a9939bd093b8a941fd028a/PROJECT/Git/module-context.drawio.png)

# 4. Analysis


# 5. Design


# 6. Implementation


# 7. Module Tests

