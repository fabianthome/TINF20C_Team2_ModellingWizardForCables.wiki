# 1. Scope

The Module Documentation (MOD) describes the architecture, the interfaces and the main features of the module. The
individual functions are tested in advance and their results are documented here. It can also serve as a programming or
integration manual for the module.

# 2. Abbreviations

**AML** Automation Mark-up Language is an open standard data format for storing and exchanging plant planning data.

**API** Application Programming Interface

**CORS** Cross-Origin Resource Sharing

**GUI** Graphical User Interface

**HTTP** Hypertext Transfer Protocol

**JSON** JavaScript Object Notation

**REST** Representational State Transfer

**SAS** Software Architecture Specification

**SRS** System Requirements Specification

# 3. Module Requirements

## 3.1. User View

The GUI module provides an interface to the user to communicate with the application. It displays information in the
user's browser windows, and takes the user inputs and forwards them to the controller module, by sending HTTP requests
over the [[REST API]] and awaiting the controller's responses.

The GUI module should implement the following aspects:

1. Run within the user's browser.
2. Get and display information about cables.
3. Offer an editor to create and modify cables.
4. Send HTTP requests and receive the related responses.

## 3.2. Requirements

## 3.3. Module Context

The GUI module makes up the frontend of this web application, it communicates with the backend by using the
[[REST API]], using which it sends HTTP requests to the controller module and then awaits the related HTTP
responses.

![Module context](https://raw.githubusercontent.com/fabianthome/TINF20C_Team2_ModellingWizardForCables/6ed62be043eed63ff1a9939bd093b8a941fd028a/PROJECT/Git/module-context.drawio.png)

# 4. Analysis

# 5. Design

## 5.1. Risks

browser support

api

cors

# 6. Implementation

tbd

# 7. Module Tests

tbd
