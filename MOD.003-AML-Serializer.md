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

The aml serializer module is an essential module to the application as it writes and reads AML files and AMLX containers.

The logger module should implement the following aspects:

1. Import components AML-files and XAML-containers.
2. Modify loaded components based on changes defined by the controller.
3. Generate and export AML-files for components.

## 3.2. Requirements



## 3.3. Module Context

The AML serializer module mainly communicates with the controller module, as the controller module uses it to handle
requests. It provides methods to list, create, edit and delete cables which the controller module maps to corresponding
API endpoints.

The AML serializer module also writes important information and potential error messages to the logger module.

![Module context](https://raw.githubusercontent.com/fabianthome/TINF20C_Team2_ModellingWizardForCables/6ed62be043eed63ff1a9939bd093b8a941fd028a/PROJECT/Git/module-context.drawio.png)

# 4. Analysis

load aml and amlx
map aml to simplified models and back
provide models to controller
create custom aml and save
provide caex files to controller

# 5. Design

In order to serialize and deserialize AML files and AMLX containers, the AML serializer uses the library AML engine.

## 5.1. Risks

The AML serializer is built upon AML Engine, which is an external library. If this library is updated in the future, it
may no longer be compatible with the application.

In order to write AML files, the application must have permission to access these files, which may be prevented by
the operating system. In this case, the application cannot fulfil its purpose.

# 6. Implementation

The AML serializer module is implemented in the AmlSerializer class.

# 7. Module Tests

