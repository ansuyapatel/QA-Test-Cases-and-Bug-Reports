# QA-Test-Cases-and-Bug-Reports

## Project Overview

This repository demonstrates Quality Assurance testing documentation, including test cases, bug reports, test execution results, and defect tracking examples for web applications.

### Tools Used

* JIRA
* Excel
* Postman
* SQL
* Chrome DevTools

### Testing Types

* Functional Testing
* Regression Testing
* Smoke Testing
* User Acceptance Testing (UAT)
* API Testing
* Database Validation

---

# Sample Test Case

## Login Functionality

| Test Case ID | TC_LOGIN_001 |
| ------------ | ------------ |
| Module       | Login        |
| Priority     | High         |
| Test Type    | Functional   |

### Preconditions

* User account exists
* Application is accessible

### Test Steps

1. Open application URL
2. Enter valid username
3. Enter valid password
4. Click Login

### Expected Result

User should successfully login and navigate to Dashboard page.

### Actual Result

User successfully logged into Dashboard.

### Status

Pass

---

# Sample Test Case

## Invalid Password Validation

| Test Case ID | TC_LOGIN_002 |
| ------------ | ------------ |
| Module       | Login        |
| Priority     | High         |

### Test Steps

1. Enter valid username
2. Enter invalid password
3. Click Login

### Expected Result

System should display "Invalid Credentials" error message.

### Actual Result

System displayed error message correctly.

### Status

Pass

---

# Sample Bug Report

## BUG_001

### Summary

Login button becomes unresponsive after multiple failed login attempts.

### Severity

High

### Priority

High

### Environment

Chrome Version 136
Windows 11

### Steps to Reproduce

1. Navigate to Login page
2. Enter incorrect password 5 times
3. Enter correct password
4. Click Login button

### Expected Result

User should login successfully.

### Actual Result

Login button remains disabled.

### Status

Open

### Assigned To

Development Team

---

# Defect Lifecycle

New → Assigned → In Progress → Fixed → Retest → Closed

---

# Test Metrics

* Total Test Cases: 100
* Executed: 95
* Passed: 88
* Failed: 7
* Defects Logged: 15
* Critical Defects: 2
* High Severity Defects: 5

---

# Author

Ansuya Patel

Quality Assurance Engineer | Data Analyst | Process Improvement Professional
