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

The module documentation (MOD) describes the architecture, the interfaces and the main features of the module. The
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

The controller module is the core of this application as it connects the GUI (MOD.001) and provides communication with
the AML serializer (MOD.003), which provides the main functionality of the application. It receives HTTP requests via
the [[REST API]] validates them and then controls the AML serializer to generate the correct results, which it then
responds to the GUI with.

The controller module should implement the following aspects:

1. Receive and HTTP requests from the GUI module.
2. Validate the requests.
3. Actuate the AML serializer module based on these requests.
4. Respond to request from GUI module.

## 3.2. Requirements

The controller module takes part in fulfilling the majority of the product requirements it provides the communication of
the data required to fulfill them. However, those requirements also require the GUI (MOD.001) and AML serializer (
MOD.003) in order to be fully implemented. These requirements include:

- /LF10/:  The application must be able to present the user with a listing of currently available cables.

- /LF30/:  The application shall be able to refresh the list of available cable connectors.

- /LF40/:  The application must be able to delete a cable connector from the file system to remove it from the list of
  available cable connectors.

- /LF60/:  The application shall be able to display the details to any cable model in a list of cables.

- /LF70/:  The application shall be able to take the user input data as file and save it in a suitable location on disk.

- /LF80/: The application shall be able to convert a cable model to AML compliant format and export it for user
  download.

## 3.3. Module Context

The controller module functions as the core of the application and thus interacts with all the other modules in order to
control them.

It provides to the GUI (MOD.001) the content for the user to view and modify. It receives requests from the GUI and
responds to these. It may receive requests to get, modify and delete cables, as well es associated files.

Upon receiving these requests, they are validated and then passed to the AML Serializer (MOD.003), which fulfils the
tasks given by the controller and returns the data and files for the controller to send back to the GUI.

The controller module also interfaces with the logger (MOD.004) in order to keep track of important events and give
detailed information about errors.

![Module context](https://raw.githubusercontent.com/fabianthome/TINF20C_Team2_ModellingWizardForCables/6ed62be043eed63ff1a9939bd093b8a941fd028a/PROJECT/Git/module-context.drawio.png)

# 4. Analysis

The purpose of the controller is to handle user inputs sent from the GUI and control the other modules based on these
inputs, therefore handling most of the communication between modules.

The controller communicates with the GUI via the schemata defined in the [[REST API]]-documentation, as it is the
frontend of this application, while the Controller the part of the backend that is responsible for providing these
api-endpoints.

# 5. Design

In order to handle user inputs sent from the GUI, control the AML serializer and supply responses and other important
information the controller has to accomplish the following tasks in given order:

1. Receive the HTTP requests sent from the GUI.
2. Decode and validate the contents of the requests.
3. Inform the logger about the incoming requests and potential errors during decoding.
4. Control the AML serializer based on the requests.
5. Generate HTTP responses based on the AML Serializer's results.
6. Send the responses back to the GUI.

In order to successfully communicate with frontend, the controller must follow the schemata defined in the [[REST API]]
-documentation for both HTTP requests and responses.

## 5.1. Risks

Communication between the frontend and backend may fail if:

- Requests are not send to the correct address and path.
- The frontend is hosted at an unknown address, resulting in requests being blocked by the CORS policy.
- The API definition is updated, but the corresponding updates are missing on either frontend or backend.

# 6. Implementation

The ASP.NET web-server used by the controller is initialised in the `Programm` class. The CORS policy is set to allow
requests coming from the GUI using the `Access-Control-Allow-Origin` header.

The controller uses the classes `ProductsController`, `ProductDetailsController` and `FileController` contained within
the `Controllers/` directory in order to implement the endpoints for different areas of functionality.

| Class                      | Routes                                                                                        |
|----------------------------|-----------------------------------------------------------------------------------------------|
| `ProductsController`       | `GET /products`                                                                               |
| `ProductDetailsController` | `GET /product-details/{id}`<br>`POST /product-details/{id}`<br>`DELETE /product-details/{id}` |
| `FileController`           | `GET /file/{file}`<br>`POST /file/{file}`<br>`DELETE /file/{file}`                            |                                                                      |

The data for cables is formatted in JSON in order to be readable by both the C#-based controller and JavaScript-based
GUI. In order to serialize and deserialize this JSON data, the schemata are mapped onto model classes. These classes,
namely `ProductDetails`, `ProductAttributes`, `ProductConnector` and `ProductPin`, are in the `Models/` directory.

For more information about the JSON-schemata and the specific endpoints visit the [[REST API]]-documentation.

# 7. Module Test
## 7.1. Component Testplan
 



|**Test-ID**|**Feature ID**|**Test Specification**|
|:-:|-|-|
|TS-001|LF70| This test is done from a black-box-view. This test verifies that the CreateProduct() method works correctly. |
|TS-002|LF40 |This test is done from a black-box-view. This test verifies that the DeleteProduct() method works correctly. |
|TS-003|LF60| This test is done from a black-box-view. This test verifies that GetPossibleConnectors() works correctly. |
|TS-004|LF60 |This test is done from a black-box-view. This test verifies that the GetProductDetails() works correctly.|
|TS-005|LF10| This test is done from a black-box-view. This test verifies that the GetProducts() works correctly. |


## 7.2. Component Testreport
|**Test-ID**|**Pass/Fail**|It failed: Test Observation |Date|Tester|
|:-:|-|:-:|:-:|:-:|
|TS-001|PASS||2022-05-06|Leon Amtmann |
|TS-002|PASS||2022-05-06|Leon Amtmann |
|TS-003|PASS||2022-05-06|Leon Amtmann |
|TS-004|PASS||2022-05-06|Leon Amtmann |
|TS-005|PASS||2022-05-06|Leon Amtmann |
|TS-006|PASS||2022-05-06|Leon Amtmann |
|TS-007|PASS||2022-05-06|Leon Amtmann |