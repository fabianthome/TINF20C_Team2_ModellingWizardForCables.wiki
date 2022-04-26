<!--### Table of Contents

- [1. Introduction](#1-introduction)
    - [1.1. Glossary](#11-glossary)
- [2. System Overview](#2-system-overview)
    - [2.1. System Environment](#21-system-environment)
    - [2.2. Software Environment](#22-software-environment)
- [3. Quality Concept](#3-quality-concept)
    - [3.1. Functionality](#31-functionality)
    - [3.2. Maintainability](#32-maintainability)
    - [3.3. Usability Concept](#33-usability-concept)
- [4. Architectural Concept](#4-architectural-concept)
- [5. System Design](#5-system-design)
- [6. Subsystem Specification](#6-subsystem-specification)
    - [6.1. MOD.001 Graphical User Interface (GUI)](#61-mod001-graphical-user-interface-gui)
    - [6.2. MOD.002 Controller](#62-mod002-controller)
    - [6.3. MOD.003 AML-Serializer](#63-mod003-aml-serializer)
    - [6.4. MOD.004 Logger](#64-mod004-logger)
- [7. Technical Concepts](#7-technical-concepts)
    - [7.1. Persistence](#71-persistence)
    - [7.2. User Interface](#72-user-interface)
    - [7.3. Ergonomics](#73-ergonomics)
    - [7.4. Communication with other IT-Systems](#74-communication-with-other-it-systems)
    - [7.5. Deployment](#75-deployment)
    - [7.6. Data Validation](#76-data-validation)
    - [7.7. Exception Handling](#77-exception-handling)
    - [7.8. Logging](#78-logging)
    - [7.9. Internationalisation](#79-internationalisation)
    - [7.10. Testability](#710-testability)
    - [7.11. Availability](#711-availability)
-->
# 1. Introduction

The goal of this project is to develop a web-based application which allows the user to easily configure cables, add
device interfaces, ports, and data attachments using a user-friendly GUI. AutomationML packages corresponding to the
rules for AML component models are to be created as file output.

## 1.1. Glossary

**.NET** The .NET Framework is a software development and runtime environment developed by Microsoft for Microsoft
Windows.

**AML** Automation mark-up language is an open standard data format for storing and exchanging plant planning data.

**Angular** Angular is an open-source web application framework based on TypeScript.

**HTML** HyperText Markup Language is the standard language for documents meant to be displayed in browsers.

**GUI** Graphical User Interface.

**Node.js** Node.js is an open-source back-end JavaScript runtime environment.

# 2. System Overview

The system will work by providing users a GUI within which they can configure the properties of cable. For that, the
user will be presented with different connector types and various other attributes to select. Upon request, the
application will parse these desired properties to an AutomationML file.

## 2.1. System Environment

The modelling wizard for cable-models is accessible through the Angular front-end within the website of the cable online
shop. The user can export the configuration, he made, to an AutomationML file. This export alongside other logic, is
handled by a backend (C#, Node.js ?).

## 2.2. Software Environment

The application relies on the framework [Angular](https://angular.io/), which uses the back-end JavaScript runtime
environment [Node.js](https://nodejs.org/). When the application running, the user can access the GUI with any browser
supporting the [HTML 5 standard](https://html.spec.whatwg.org/multipage/).

# 3. Quality Concept

The primary goal of this system is to surpass the solutions of other cable online shops. In order to archive this,
different criteria of goals are considered. These include:

## 3.1. Functionality

The export of the configuration to an AutomationML file, should allow for better storage and exchange of these
configurations between systems and stakeholders. Because AML is an open standard, this export would enable a better
distribution of cable-configurations within the industry.

## 3.2. Maintainability

Because every system needs maintenance, a major focus of this project lies within dividing the system into maintainable
modules. Dividing the software into smaller modules should help to make the software easier to analyze, maintain and
modify.

## 3.3. Usability Concept

The usability of the application is the main factor that determines whether users will consider it worth using. In order
to assure usability, the following criteria are to be considered and maintained:

- **Intuitiveness**: The user should not require training or much experience with the application in order to understand
  and use it. Thus, the layout and features should be self-explanatory.

- **Efficiency**: The application should enable users to achieve high productivity when used. Therefore, the application
  should require low amount of steps to be taken in order for the user to reach a desired result. Additionally, it
  should provide powerful features that make skipping trivial work possible.

- **Reliability**: The application should also have a low error rate, so users can trust it to produce the correct
  results consistently. Additionally, it should aid users in avoiding mistakes enable them to fix occurring mistakes
  quickly.

- **Satisfaction**: The application should feel pleasant to use and get users to subjectively determine that they like
  it.

It is critical that these characteristics are incorporated within the application, however, they must be balanced and
compromised between them have to be made, while the functionality of the application has to be maintained.

In order for the GUI to maintain these characteristics, the following guidelines are taken into consideration.

- **Appearance**: The GUI should feature a pleasant color palette, featuring a soft primary and matching secondary
  color, as well as a vibrant accent color for highlighting. Additional colors are generally to be avoided, but may be
  used to signal special meaning, such as green for success and red for warnings.

- **Consistency**: The GUI should use the same color palette across all of its elements and display elements objects in
  similar ways. Likewise, elements that look similar should behave similarly.

- **Simplicity**: The GUI should always contain a limited about of elements at one time to allow the user to quickly
  recognize the displayed elements and their functionality. Different parts of the GUI should be accessible with few and
  non-convoluted steps.

- **Expressiveness**: Texts should generally be kept short and concise in order to convey meaning quickly. When
  possible, expressive icons should be used to convey meaning visually. Elements representing physical objects should
  contain images displaying that object. Special elements, such as input fields, should be marked in a special manner to
  easily distinguish them.

# 4. Architectural Concept

Almost all the logic is contained in the controller, which thus forms the center of the entire system architecture and
contains the functionalities. There is basically only one layer that is accessible to the user, the GUI.<br>

![Architecture diagram](https://github.com/fabianthome/TINF20C_Team2_ModellingWizardForCables/blob/master/PROJECT/Git/Architectural_Concept.png)

The controller is the main control unit. It is responsible for the communication with the GUI and the external systems
added. This interface is the core of the whole plugin and is responsible for functionalities, but also the integration
of additional functions like listing or loading AMLX packages.

# 5. System Design

![System Design](https://raw.githubusercontent.com/fabianthome/TINF20C_Team2_ModellingWizardForCables/8e5291930f9c0e69cd63591a0489499303567195/PROJECT/Git/system-design.drawio.png)

The system of the modelling wizard for cable-models is characterized by its web-GUI for cable online-shops. This web-GUI is implemented with Angular. 
The users need the system for configuration of their cables within the browser interface. Afterwards they can download the current configuration in form of an AutomationML-package that applies to the rules for AML-Component models (AML-DDs).

# 6. Subsystem Specification

## 6.1. MOD.001 Graphical User Interface

This module specifies and implements the graphical user interface (GUI) and manages all possible in- and outputs.

<MOD.001> | Graphical User Interface
--- | ---
System requirements covered | /LF10/, /LF20/, /LF50/
Services | - Handle the user input <br>- View existing cables <br>- Create, modify and delete cables<br>- Provide images and documents for specific cables <br>- Communicate changes to backend
Interfaces | Frontend of the [[REST API]]
External Data | ---
Storage Location | frontend/src/app/
Module documentation | [[MOD.001 Graphical User Interface]]

## 6.2. MOD.002 Controller

The controller manages incoming request and the conversation between the user and the database.

<MOD.002> | Controller
--- | ---
System requirements covered | /LF10/, /LF30/, /LF40/
Services | - Respond to the GUI requests <br>- Load requested files and other data <br>- Get AML data from AML Serizalizer
Interfaces | - Backend of the [[REST API]]<br>- Send information to Logger<br>- Control operations in AML Serializer
External Data | ---
Storage Location | CableWizardBackend/Controllers/
Module documentation | [[MOD.002 Controller]]

## 6.3. MOD.003 AML Serializer

The serializer converts the information about a particular cable in the database into a AutomationML-compliant format
and transfer that data to the controller.

<MOD.003> | AML Serializer
--- | ---
System requirements covered | /LF50/
Services | - Convert cable information to file <br>- Provide structured AML packages
Interfaces | - Getting and setting AML data for Controller <br>- Logging events and errors
External Data | - AML files
Storage Location | CableWizardBackend/AmlSerializer.cs
Module documentation | [[MOD.003 AML Serializer]]

## 6.4. MOD.004 Logger

The Logging module provides the logic for logging the systems status and the current state of <br>conversion. This
information will help the users to understand the converting process and achieve error information if necessary.

<MOD.004> | Logger
--- | ---
System requirements covered | /LF10/, /LF40/
Services | - Write timestamped information about events to the console and logfiles.
Interfaces | - Info, Warn, Error and Fatal methods to communicate messaged to be logged.
External Data | - Log files
Storage Location | CableWizardBackend/Logger.cs
Module documentation | [[MOD.004 Logger]]

# 7. Technical Concepts

## 7.1. Persistence

The application does not require storing data between sessions. The data required for possible connectors and cable
attributes is read but never modified by the application. The files containing this data can be manually edited to
change the product range.

## 7.2. User Interface

The graphical user interface (GUI) is the interface between user and program logic. The user can use this GUI to select
from connector types and cable properties and then download the product data in the form of an AML file.

## 7.3. Ergonomics

It is important for an ergonomic GUI to be intuitive, and the user experience as appealing as possible. This includes
making sure that the GUI is visually appealing and that it is designed in such a way that the user intuitively
understands how to use it.

## 7.4. Communication with other IT-Systems

The software currently does not require communication with external IT-Systems. Developers can integrate the application
into other websites.

## 7.5. Deployment

To deploy the application, the content of production build directory must be moved to a web server. Because these files
are static, they can be hosted on any web server capable of serving files, such as Node.js or .NET.

## 7.6. Data Validation

Data validation is guaranteed by only providing the user valid cable properties to choose from.

## 7.7. Exception Handling

If unexpected exceptions arise, its stack trace will be written out in order to allow finding and resolving the issue in
future builds.

## 7.8. Logging

The application generates log files while running. These logs contain relevant information about occurring events within
the application combined with timestamps.

## 7.9. Internationalisation

The language used within the GUI as well as the manual and readme files is english. Other languages are not supported.

## 7.10. Testability

The software is composed of different modules. These modules are tested separately. The system tests the system test
plan will provide more information, and the system test report will contain the results.

## 7.11. Availability

The software is only distributed on GitHub.