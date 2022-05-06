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

The GUI module is responsible for displaying information and taking user inputs, and thus takes part in fulfilling all
requirements that involve direct user interaction. These requirements include:

- /LF10/: The application must be able to present the user with a listing of currently available cables.

- /LF20/: The user shall be able to navigate through the application by clickable user interface.

- /LF30/: The application shall be able to refresh the list of available cable connectors.

- /LF50/: The application shall be capable of receiving a search string by a user and then filter the current display
  list for that string.

- /LF60/: The application shall be able to display the details to any cable model in a list of cables.

## 3.3. Module Context

The GUI module makes up the frontend of this web application, it communicates with the backend by using the
[[REST API]], using which it sends HTTP requests to the controller module and then awaits the related HTTP responses.

![Module context](https://raw.githubusercontent.com/fabianthome/TINF20C_Team2_ModellingWizardForCables/6ed62be043eed63ff1a9939bd093b8a941fd028a/PROJECT/Git/module-context.drawio.png)

# 4. Analysis

The GUI should have the ability to both present all existing cables and display detailed information about a specific
cable to the user. In order to do this, the application should be split into different pages that can be navigated
between, one of these being a page to browse cables and the other a page to view and modify a specific cable.

The pages must communicate to the backend using the [[REST API]], however they should not individually be concerned with
the specifics of this. Therefore, a shared API service class is required to encapsulate the communication to the
backend.

# 5. Design

The GUI is split into a page to browse existing cables and a page to view and edit specific cables. These pages are
mapped to different paths within the URL.

The browsing page loads every cable and displays them in a grid of cards that contain basic information about the cable.
It features a sidebar with options to search and filter these cables, which results in cables being hidden from this
list. At the end of the list is an empty card for creating new cables.

The cable editor page takes the ID of the desired cable as a parameter from the URL. If no ID is given, a new cable is
created from a blank template instead. All properties are editable except the ID. The editor features buttons to cancel
and to save the changes.

Both pages communicate with the backend using a shared API service class, that provides methods that handle the HTTP
requests and responses.

## 5.1. Risks

The GUI uses the HTML5 standard, which is generally supported by common browsers, however the support for this on any
browser cannot be guaranteed. Lack of support for this standard may introduce problems ranging from elements being
displayed incorrectly to key functions being unusable, depending on which features are not supported by the browser.

In addition, communication between the GUI and controller may fail if:

- Requests are not send to the correct address and path.
- The frontend is hosted at an address unknown to the backend, resulting in requests being blocked by the CORS policy.
- The API definition is updated, but the corresponding updates are missing on either frontend or backend.

# 6. Implementation

The GUI is written using the Angular framework. This allows different elements of the GUI to be split into components,
which contain their own html-template, css-styling and typescript code. The components are in the `app/components/`
directory.

| Component              | Description                                                                                  |
|------------------------|----------------------------------------------------------------------------------------------|
| App                    | The root component upon which the website is built.                                          |
| Header                 | Is always displayed at the top of the page and contains the app title.                       |
| CableSearch            | The main site that contains sidebar with search/filter options and a CableSearchGrid.        |
| CableSearchGrid        | Displays a list of cables in a grid. Clicking on a cable will open the corresponding Editor. |
| CableSearchNumberRange | Contains input fields for number ranges to filter attributes with.                           |
| Editor                 | Displays detailed information about a cable and lets the user modify it.                     |

The Angular AppRoutingModule is configured to map URL paths to their corresponding sites. The root route `<address>/`
leads to the CableSearch component, while the `<address>/editor/<id>/` route leads to the Editor component, with
the `<id>` specifying which cable is being edited.

The components can use the DataService via dependency injection to send API requests to the backend and display the
received data. It wraps the builtin HttpClient class, which offers functionality to send HTTP requests and return the
deserialized response using observables.

The JSON schemata used for the [[REST API]] are mapped onto TypeScript interfaces, which can be found in
the `app/models/` directory.

# 7. Module Tests

Automated Unit Test cases are not possible because there is interaction with a user necessary. Instead, this module is also covered by test in the [System Test Report](https://github.com/fabianthome/TINF20C_Team2_ModellingWizardForCables/wiki/System-Test-Report).
