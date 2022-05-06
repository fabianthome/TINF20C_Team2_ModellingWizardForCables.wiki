# 1. Scope
The System Test Report details the tests run and their results. Eventual unit tests are contained in the Module definitions themselves. 

# 2. Definitions

**TC:** Test Case

**TS:** Test Suite

**TD:** Test Data

**AML:** Automation Markup Language

**CAEX:** Computer Aided Engineering Exchange (Dateityp)

**STR:** System Test Report

**STP:** System Test Plan


# 3. Test Objects

| Ref.-ID | Product Number | Product Name | 
|---------|----------------|--------------|
| 1       |  V 1.0         | Modelling Wizard for Cables |
 
# 4. Results of Testsuite \<TS-001: Local installation\> 
## 4.1 Results of \<TC-001-001\> Access front end on local machine
|**Testcase ID:**| TC-001-001 |
|--|--|
|**Testcase Name:** | Access front end on local machine |
|**Req.-ID:**| LF10 |
|**Test Setup:** | Install the wizard following the steps in the [Installation Guide](https://github.com/fabianthome/TINF20C_Team2_ModellingWizardForCables#installation-and-usage) |

**Test Steps:**

| Step | Action | Expected result | Actual Result |
|------|--------|-----------------|---------------|
| 1    | Execute the front end and back end and open the front end webpage at [localhost](http://localhost:4200/). | The front end cable display list is displayed. | The front end cable display list is displayed. |

**Tester:** Leon Amtmann

**Date:** 06.05.2022

**Testcase Result:** PASS

# 5. Results of Testsuite  \<TS-002: Overview and Navigation\>
## 5.1 Results of \<TC-002-001\> (Filtering of displayed cables)
|**Testcase ID:**| TC-002-001 |
|--|--|
|**Testcase Name:** | Filtering of displayed cables |
|**Req.-ID:**| LF10 LF30 LF50 |
|**Test Setup:** | See TD-002-001 in the [STP](https://github.com/fabianthome/TINF20C_Team2_ModellingWizardForCables/wiki/System-Test-Plan) |

**Test Steps:**
| Step | Action | Expected result | Actual result |
|------|--------|-----------------|---------------|
| 1    | Open front end | Display list presents itself | Display list presents itself |
| 2    | Enter a string into the search bar | Display list narrows down to only show cables which names contain the search string. | see below for different test cases |
| 3    | Enter an attribute value in the appropriate field below the search bar and choose whether cables where the attribute is unknown should be shown | Display list further narrows down to only show cables which also fit the attributes provided. | see below for different test cases |

| Dataset | Expected indices | Actual indices | Result |
|---------|------------------|----------------|--------|
| 1       | 1, 2 | 1, 2 | PASS |
| 2       | 2, 3 | 2, 3 | PASS |
| 3       | \<empty\> | \<empty\> | PASS |
| 4       | 2 | 2 | PASS |

**Tester:** Leon Amtmann, Calvin Friedrich

**Date:** 06.05.2022

**Testcase Result:** PASS

## 5.2 Results of \<TC-002-002\> (Accessing cable details view by clicking on overview cable)
|**Testcase ID:**| TC-002-002 |
|--|--|
|**Testcase Name:** |Accessing cable details view by clicking on overview cable|
|**Req.-ID:**| LF20 |
|**Test Setup:** | not necessary |

**Test Steps:**
| Step | Action | Expected result | Actual result |
|------|--------|-----------------|---------------|
| 1    | Open front end | Display list presents itself | Display list presents itself |
| 2    | Click on cable name or image | Cable details are presented to the user | Cable details are presented to the user |

**Tester:** Leon Amtmann

**Date:** 06.05.2022

**Testcase Result:** PASS

## 5.3 Results of \<TC-002-003\> (Accessing cable details view by clicking on overview cable)
|**Testcase ID:**| TC-002-003 |
|--|--|
|**Testcase Name:** | Accessing overview list by browser back button and GUI |
|**Req.-ID:**| LF20 LF60 |
|**Test Setup:** | Tested four times: Browser back button, Cancel Button, Save Button (save functionality tested in TC-003-002 and TC-003-003), Icon in top left corner |

**Test Steps:**
| Step | Action | Expected result | Actual result |
|------|--------|-----------------|---------------|
| 1    | Open front end | Display list presents itself | Display list presents itself
| 2    | Open cable details view by clicking on a cable | Cable details are displayed | Cable details are displayed |
| 3    | Click on specified button | Cable overview list is again presented to the user | see below for different executions |

| Button | Effect | Result |
|--------|--------|--------|
| Browser back button | Cable overview list is again presented to the user | PASS |
| Cancel button | Cable overview list is again presented to the user | PASS |
| Save button | Cable overview list is again presented to the user | PASS |
| Icon | Cable overview list is again presented to the user | PASS |

# 6. Results of Testsuite \<TS-003: Cable Editing\>
## 6.1 Results of \<TC-003-001\> (Create new cable based on user specified input)
|**Testcase ID:**| TC-003-001 |
|--|--|
|**Testcase Name:** | Create new cable based on user specified input |
|**Req.-ID:**| LF70 |
|**Test Setup:** | The application should be run locally or the wizard should be used via the website. |

**Test Steps:**
| Step | Action | Expected result | Actual result |
|------|--------|-----------------|---------------|
| 1    | Open front end | Display list presents itself | Display list presents itself |
| 2    | Click on add button | Cable editor is presented to the user | Cable editor is presented to the user |
| 3    | Input cable data | Cable data is shown in editable form to the user, cable is not yet saved. | Cable data is shown in editable form to the user, cable is not yet saved. |
| 4    | Hit save button | Cable is saved and now available in the cable overview list. | Cable is saved and now available in the cable overview list. The resulting cable can be found below |

| Dataset | Filename | Result |
|---------|----------|--------|
***TBD***

**Tester:** Leon Amtmann, Calvin Friedrich

**Date:** 06.05.2022

**Testcase Result:** PASS
## 6.2 Results of \<TC-003-002\> (Edit details of existing cable with valid data)
|**Testcase ID:**| TC-003-002 |
|--|--|
|**Testcase Name:** | Edit details of existing cable with valid data |
|**Req.-ID:**| LF60, LF70 |
|**Test Setup:** | The application should be run locally or the wizard should be used via the website. At least one valid cable should exist, else at least one needs to be created. |

**Test Steps:**
| Step | Action | Expected result | Actual Result |
|------|--------|-----------------|
| 1    | Open front end | Display list presents itself | Display list presents itself |
| 2    | Click on cable to be edited | Cable details present themselves | Cable details present themselves |
| 3    | Click on attribute or specification list | List containing attributes or specifications opens | List containing attributes or specifications opens | 
| 4    | Enter test data into the field | Field now contains edited data | Field now contains edited data |
| 5    | Hit save button | Cable is saved and now available in the cable overview list. | For resulting files, based on TD-003-002 in the [STP](https://github.com/fabianthome/TINF20C_Team2_ModellingWizardForCables/wiki/System-Test-Plan) see below |

| Dataset | Resulting cable file | Result |
|---------|----------------------|--------|
| 1       | firstcable.aml       | PASS   |
***TBD***


**Tester:** Antonia Wermerskirch

**Date:** 04.05.2020

**Testcase Result:** PASS
## 6.3 Results of \<TC-003-003\> (GUI Input file selection via drag and drop)
|**Testcase ID:**| TC-003-003 |
|--|--|
|**Testcase Name:** | GUI Input file selection via drag and drop |
|**Req.-ID:**| LF70, LF90|
|**Test Setup:** | The DD2AML software should be downloaded and ready to run the setup for installation.|

**Test Steps:**
|**Step**|**Action**|**Expected result**|**Actual Result**|
|:-:|-|-|-|
|1|Install the DD2AML Software and open the GUI.|The software is installed and the GUI window opens.|With installed DD2AML Software the GUI window opens.|
|2|Open the file explorer and select any file. Drag the selected file and drop it into the GUI input text field.| If the selected file has a valid file suffix, its absolute file path will appear in the input field. If it has an invalid suffix, it is not possible to drop the file into the input field.| If a suffix is allowed, the file can be placed in the input field, then the absolute file path of the file is in the input field. For each invalid suffix, the mouse pointer changes to a no-drop symbol, when the file is dragged into the input field and it is not possible to drop the file.|

**Tester:** Antonia Wermerskirch

**Date:** 04.05.2020

**Testcase Result:** PASS
## 6.4 Results of \<TC-003-004\> (GUI Output file path generation)
|**Testcase ID:**| TC-003-004 |
|--|--|
|**Testcase Name:** | GUI Output file path generation |
|**Req.-ID:**| LF70, LF90|
|**Test Setup:** | The DD2AML software should be downloaded and ready to run the setup for installation. Example files from GSD, IODD and CSP+ must be available.|

**Test Steps:**
|**Step**|**Action**|**Expected result**|**Actual Result**|
|:-:|-|-|-|
|1|Install the DD2AML Software and open the GUI.|The software is installed and the GUI window opens.|With installed DD2AML Software the GUI window opens.|
|2|Select a valid file of IODD, CSP+ or GSD format in the Input text box.| As soon as the file including file path is in the input field, an output file is suggested for the same directory. The output file has the suffix .amlx and does not have the file format of the input file in its name.|For an IODD file, "-IODD1.1" is removed from the file name. For a CSP+ file, only the extension .cspp is replaced by .amlx. With the GSD file "GSD-" is removed from the name. The output file with the file path of the input file is displayed in the output text field.|

**Tester:** Antonia Wermerskirch

**Date:** 04.05.2020

**Testcase Result:** PASS

# 7. References