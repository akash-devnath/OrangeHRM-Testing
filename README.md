# OrangeHRM – Web Application Testing

## Project Overview

This project focuses on testing the OrangeHRM web application to evaluate its functionality, user interactions, input validation and overall application behaviour.

The project demonstrates practical software QA activities, including manual testing, test documentation, defect reporting, API testing and UI automation.

**Application:** [OrangeHRM Demo](https://opensource-demo.orangehrmlive.com/)

**Testing Tools:** Jira, Postman, Selenium WebDriver, Python, GitHub

**Environment:** Windows | Google Chrome

---

## Project Objectives

- Evaluate the functionality of different OrangeHRM modules.
- Identify unexpected application behaviour and potential defects.
- Perform positive and negative testing on application features.
- Design and execute test cases.
- Document test results and reproducible defects.
- Perform REST API testing using Postman.
- Automate selected UI test cases using Selenium WebDriver.

---

## Application Modules

The following modules are included in the testing scope:

| Module | Testing Areas |
|---|---|
| Login | Authentication and input validation |
| Dashboard | Navigation and UI functionality |
| PIM | Employee creation, search and management |
| Admin | User management and account validation |
| Leave | Leave applications and management |

---

## Testing Approach

### 1. Manual Testing

**Status: Completed**

Manual testing documentation and initial application exploration have been completed.

Testing activities include:

- Functional Testing
- Exploratory Testing
- UI Testing
- Positive and Negative Testing
- Form Validation
- Employee Management Testing
- User Management Testing
- Test Documentation and Bug Reporting

### 2. API Testing

## API Testing – Postman

Performed API testing using Postman to validate employee data retrieval and practise common HTTP methods.

**Testing Activities:**
- Tested GET requests to retrieve employee data from OrangeHRM.
- Practised POST, PUT and DELETE requests using JSONPlaceholder.
- Validated HTTP status codes, response time, JSON structure and employee data.
- Implemented seven automated API assertions using Postman test scripts.
- Tested API authentication and handled expired session responses.

**Tools:** Postman, REST API, JSON, HTTP Methods

**API Testing Report:** [View API Testing Report](API-Testing/API-Test-Report.md)

---

## Project Structure

```text
OrangeHRM-Testing/
├── API-Testing/
│   ├── API-Test-Report.md
│   └── OrangeHRM-API-Testing.postman_collection.json
├── Manual-Testing/
├── Automation-Testing/
├── Screenshots/
└── README.md
```

### 3. UI Automation Testing

*## Automation Testing – Selenium with Python

Performed UI automation testing on the OrangeHRM demo application using Selenium WebDriver and Python.

**Testing Activities:**
- Automated login with valid credentials.
- Verified rejection of invalid login credentials.
- Tested empty username and password validations.
- Verified password masking and login button functionality.
- Checked successful dashboard navigation.
- Created and executed 7 Selenium test scripts.

**Tools:** Python, Selenium WebDriver, Google Chrome

**Automation Test Report:** [View Selenium Test Report](Automation-Testing/Test-Execution-Report.md)

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Jira | Test management and task tracking |
| Postman | REST API testing |
| Selenium WebDriver | Browser automation |
| Python | Automation scripting |
| Google Chrome | Browser testing |
| Git & GitHub | Version control and project documentation |

---

## Repository Structure

```text
OrangeHRM-Testing/
│
├── Bug-Reports/
│
├── Evidences/
│
├── Test-Cases/
│
├── Test-Execution/
│
├── Test-Plan/
│
├── Test-Scenario/
│
└── README.md
```

---

## Project Documentation

| Document | Description |
|---|---|
| Test Plan | Testing objectives, scope and approach |
| Test Scenarios | Identified testing scenarios |
| Test Cases | Detailed test steps and expected results |
| Bug Reports | Documented application defects |
| Test Execution | Test execution results |
| Evidences | Screenshots and supporting testing evidence |

---

## Learning Outcomes

- Understanding practical software testing workflows.
- Designing and executing test cases.
- Identifying and documenting application defects.
- Using Jira for test activity management.
- Performing API validation using Postman.
- Automating browser interactions using Selenium and Python.

---

## Project Status

| Workstream | Status |
|---|---|
| Manual Testing | Completed |
| Test Documentation | Completed |
| API Testing | In Progress |
| Selenium Automation | In Progress |

---

**Project Type:** Software Quality Assurance / Web Application Testing

**Application Under Test:** OrangeHRM Demo

**Repository:** OrangeHRM Web Application Testing Portfolio
