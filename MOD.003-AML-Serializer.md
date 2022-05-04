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


# 5. Design


# 6. Implementation


# 7. Module Tests

