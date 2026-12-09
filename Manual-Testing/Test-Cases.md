# Test Cases

## TC-01: Login with Valid Credentials

**Scenario ID:** TS-01

**Module:** Login

**Preconditions:** User is logged out and OrangeHRM is accessible.

**Test Data:**
- Username: Admin
- Password: admin123

**Steps:**
1. Open OrangeHRM.
2. Enter username.
3. Enter password.
4. Click Login.

**Expected Result:** User should successfully log in and reach the Dashboard.

**Actual Result:** User log in successfully and Dashboard Page Opens.

**Status:** Pass

---

## TC-02: Login with Invalid Credentials

**Scenario ID:** TS-02

**Module:** Login

**Preconditions:** User is on the Login page.

**Test Data:**
- Username: @#$#$@
- Password: 322342

**Steps:**
1. Open OrangeHRM.
2. Enter invalid username.
3. Enter invalid password.
4. Click Login.

**Expected Result:** Login should be rejected and an appropriate error message should appear.

**Actual Result:** Login Rejected and an appropritae error message appeared.

**Status:**  Pass

## TC-03: Verify Dashboard Navigation

**Scenario ID:** TS-03

**Module:** Dashboard

**Actual Result:** All navigation buttons were clickable and redirected to their respective modules successfully.

**Status:** Pass

## TC-04: Create Employee with Valid Details

**Scenario ID:** TS-04

**Module:** PIM

**Test Data:**
- First Name: Akash
- Last Name: Devnath

**Actual Result:** Employee record was successfully created using valid details.

**Expected Result:** Employee record should be saved successfully and appear in the employee records.

**Status:** Pass

## TC-05: Search Employee by Name

**Scenario ID:** TS-05

**Module:** PIM

**Test Data:**
- Employee Name: Akash Devnath

**Actual Result:** Application successfully displayed the matching employee record in the search results.

**Expected Result:** Application should display employees matching the entered search criteria.

**Status:** Pass

## TC-06: Mandatory Field Validation

**Scenario ID:** TS-06

**Module:** PIM

**Test Data:**
- First Name: Empty
- Last Name: Empty

**Actual Result:** Application displayed validation messages when attempting to save the employee form without required information.

**Expected Result:** Application should prevent submission and display appropriate mandatory field validation messages.

**Status:** Pass

## TC-07: Leave Balance Validation

**Scenario ID:** TS-07

**Module:** Leave Management

**Test Data:**
- Leave Type: Vacation
- Leave Balance: Insufficient
- Leave Dates: 8-12-2026

**Actual Result:** Application displayed "Insufficient leave balance days" and prevented leave request submission.

**Expected Result:** Application should prevent leave requests when the employee has insufficient leave balance and display an appropriate validation message.

**Status:** Pass