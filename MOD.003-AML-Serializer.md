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

**AML** Automation Mark-up Language

**CAEX** Computer Aided Engineering Exchange

**IO** Input/Output

**SAS** Software Architecture Specification

**SRS** System Requirements Specification

# 3. Module Requirements

## 3.1. User View

The AML serializer module is an essential module to the application as it writes and reads AML files and AMLX
containers.

The AML serializer module should implement the following aspects:

1. Load cable data from AML files and AMLX containers.
2. Provide interfaces to get and edit cable data.
3. Modify cable data in AML files and AMLX containers and create new ones.

## 3.2. Requirements

The AML module implements the product requirements that require the serialization and deserialization of AML data. These
requirements include:

- /LF10/: The application must be able to present the user with a listing of currently available cables.

- /LF40/: The application must be able to delete a cable connector from the file system to remove it from the list of
  available cable connectors.

- /LF60/: The application shall be able to display the details to any cable model in a list of cables.

- /LF70/: The application shall be able to take the user input data as file and save it in a suitable location on disk.

- /LF80/: The application shall be able to convert a cable model to AML compliant format and export it for user
  download.

## 3.3. Module Context

The AML serializer module mainly communicates with the controller module, as the controller module uses it to handle
requests. It provides methods to list, create, edit and delete cables which the controller module maps to corresponding
API endpoints.

The AML serializer module also writes important information and potential error messages to the logger module.

![Module context](https://raw.githubusercontent.com/fabianthome/TINF20C_Team2_ModellingWizardForCables/6ed62be043eed63ff1a9939bd093b8a941fd028a/PROJECT/Git/module-context.drawio.png)

# 4. Analysis

The AML serializer is responsible for all interactions with AML files and AMLX containers. Therefore, it has to provide
to following features:

- Read CAEX documents from AML files and AMLX containers.
- Translate between CAEX document data to custom models.
- Provide data using these models to the controller.
- Change existing CAEX documents and create new ones.
- Insert CAEX documents back into AML files or AMLX containers.

# 5. Design

In order to serialize and deserialize AML files and AMLX containers, the AML serializer uses the library
[AMLEngine](https://github.com/AutomationML/AMLEngine2.1). Using this library, the module can access the cables
contained in the CAEX documents, modify them and generate new ones.

In order to be used by the controller module, the AML serializer module provides public methods to get, modify, create
and delete cables, which make use of the AMLEngine library.

| Method            | Description                              | Parameters              | Return-type          |
|-------------------|------------------------------------------|-------------------------|----------------------|
| GetProducts       | Provides a list of existing cables IDs.  | ---                     | IEnumerable\<string> |
| GetProductDetails | Gets the details of a cable by ID.       | id: string              | ProductDetails       |
| DeleteProduct     | Deletes a cable by ID.                   | id: string              | void                 |
| CreateProduct     | Creates or overwrites an existing cable. | product: ProductDetails | void                 |

## 5.1. Risks

The AML serializer is built upon AMLEngine, which is an external library. If this library is updated in the future, it
may no longer be compatible with the application.

In order to write AML files, the application must have permission to access these files, which may be prevented by the
operating system. In this case, the application cannot fulfil its purpose.

# 6. Implementation

The AML serializer module is implemented in the AmlSerializer class. It is initiated with a workdir path, which by
default is set to `data/`. It contains all AML files and AMLX containers to use. In addition, there is a template AML
file to specify the format for the newly created cables.

Each CAEXDocument contains a SystemUnitClassLib that can contain multiple product libraries which contain cables. These
product libraries are structured in a hierarchy of SystemUnitClasses and therefore require a recursive search to find
all contained cables, which can be identified by the SystemUnitClass' role attribute.

For each discovered cable a CableDetails instance is created and the ID and product library is copied, as well as cable
specific properties. Some of these properties, such as the wires and pins also require recursive searching due to
potential differences in formatting between cables.

The modification of cables works by mapping the CableDetails back to SystemUnitClasses for cables. The process for this
is the exact reverse of loading cable data, with the format of the cable being specified by the cable that is being
modified. For freshly created cables a template AML file is used to specify the exact format.

# 7. Module Tests

Due to the chosen software architecture, each controller calls the AML Serializer functions directly. Controllers are only responsible for wrapping the AML Serializer responses up into JSON objects. This is why testing the AML Serializer again is superfluous. All data input and processing is done by the superseding controllers, which have already been tested.
