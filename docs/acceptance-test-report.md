# KYUCampusGrade – Acceptance Testing Report

## 1. Introduction

This report documents the acceptance testing carried out on the KYUCampusGrade system to verify that its main functionalities work as expected.

The testing focused on mark submission, result publication, student notifications and mark retrieval.

## 2. Test Environment

- Operating System: Windows
- Programming Language: Python 3.13.7
- Communication Framework: Pyro5
- Testing Approach: Manual end-to-end acceptance testing

## 3. Acceptance Test Scenario

**Scenario:** Verify that a student can subscribe to notifications, a lecturer can submit and publish marks, and the student can receive a notification and retrieve the published mark.

| Test ID | Action | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| AT01 | Student subscribes to SPC2401 notifications. | Subscription is successful. | Subscription confirmation displayed. | PASS |
| AT02 | Lecturer submits mark 78 for KYU001. | Mark is submitted successfully. | Mark submitted successfully. | PASS |
| AT03 | Lecturer publishes SPC2401 results. | Results are published successfully. | Publication confirmation displayed. | PASS |
| AT04 | Student receives notification. | Student receives notification after publication. | Notification received successfully. | PASS |
| AT05 | Student retrieves their mark. | Published mark is displayed. | Mark of 78.0 displayed. | PASS |

## 4. Test Results

- Total acceptance test steps: 5
- Passed: 5
- Failed: 0

## 5. Conclusion

The acceptance testing was completed successfully.

The system successfully allowed a student to subscribe to notifications, a lecturer to submit and publish marks, and the student to receive a notification and retrieve the published mark.

All five acceptance test steps passed.

## 6. Supporting Evidence

Screenshots showing the following activities are available in the `docs/evidence/` directory:

1. Lecturer submitting and publishing marks.
2. Student receiving a notification.
3. Student retrieving published results.