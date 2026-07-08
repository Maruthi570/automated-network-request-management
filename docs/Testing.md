# Testing Documentation

## Project

**Automated Network Request Management**

---

# Testing Objective

The objective of testing was to verify that the application performs the complete network request lifecycle correctly, including request submission, record creation, manager approval, conditional flow execution, and email notifications.

---

# Test Environment

| Item | Value |
|------|-------|
| Platform | ServiceNow Personal Developer Instance |
| Application | Automated Network Request Management |
| Testing Type | Functional Testing |
| Browser | Google Chrome |
| Flow Designer | Enabled |
| Service Catalog | Enabled |

---

# Test Scenarios

## Test Case 1 – Submit Network Request

### Objective

Verify that users can successfully submit a Network Request through the Service Catalog.

### Steps

1. Open Service Catalog.
2. Select **Network Request**.
3. Enter all required details.
4. Submit the request.

### Expected Result

- Request is submitted successfully.
- Request Number is generated.
- Flow starts automatically.

### Status

✅ Passed

---

## Test Case 2 – Create Network Request Record

### Objective

Verify that the Flow Designer creates a record in the custom Network Request table.

### Expected Result

- Record created successfully.
- Catalog variables are mapped correctly.

### Status

✅ Passed

---

## Test Case 3 – Manager Approval

### Objective

Verify that approval is sent to the requester's manager.

### Expected Result

- Approval record created.
- Manager receives approval request.

### Status

✅ Passed

---

## Test Case 4 – Approval Path

### Objective

Verify the flow execution when the request is approved.

### Expected Result

- Request status updated.
- Approval email sent.
- Flow completed successfully.

### Status

✅ Passed

---

## Test Case 5 – Rejection Path

### Objective

Verify the flow execution when the request is rejected.

### Expected Result

- Request status updated.
- Rejection email sent.
- Flow completed successfully.

### Status

✅ Passed

---

## Test Case 6 – Email Notification

### Objective

Verify email notifications are sent to the requester.

### Expected Result

- Appropriate email received based on approval outcome.

### Status

✅ Passed

---

# Test Results Summary

| Test Case | Result |
|-----------|--------|
| Request Submission | ✅ Passed |
| Record Creation | ✅ Passed |
| Manager Approval | ✅ Passed |
| Approval Flow | ✅ Passed |
| Rejection Flow | ✅ Passed |
| Email Notification | ✅ Passed |

---

# Overall Result

All functional test cases passed successfully.

The application performs the complete network request workflow as expected, including request submission, automated record creation, approval routing, conditional processing, and email notification.

---

# Known Limitations

- Single-level approval workflow.
- No SLA tracking.
- No automatic task assignment.
- No CMDB validation.
- No asset availability verification.

---

# Conclusion

The application has been successfully tested and is functioning as designed. The implemented workflow satisfies the functional requirements of the Automated Network Request Management system. 