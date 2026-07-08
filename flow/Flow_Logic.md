# Flow Logic

## Overview

The Automated Network Request Management application uses **Flow Designer** to automate the processing of network requests submitted through the Service Catalog.

The flow eliminates manual processing by creating records, initiating approvals, sending notifications, and updating request status automatically.

---

# Flow Objective

The primary objective of the flow is to automate the complete lifecycle of a network request.

The flow performs the following operations:

- Receives the submitted catalog request
- Retrieves all catalog variables
- Creates a custom database record
- Routes the request for approval
- Sends email notifications
- Updates the request status
- Completes the workflow

---

# Flow Sequence

```text
User Submits Request
        │
        ▼
Flow Triggered
        │
        ▼
Retrieve Catalog Variables
        │
        ▼
Create Network Database Record
        │
        ▼
Request Approval
   │               │
Approved       Rejected
   │               │
   ▼               ▼
Send Email    Update Status
   │
   ▼
Update Network Database
   │
   ▼
End Flow
```

---

# Step-by-Step Logic

## Step 1 – Flow Trigger

The flow starts automatically when a user submits the **Network Request Management** catalog item.

Trigger:

- Service Catalog Request Submission

Output:

- Request information
- Catalog variables

---

## Step 2 – Retrieve Catalog Variables

Flow Designer retrieves the values entered by the user.

Examples include:

- User Name
- Email ID
- Phone Number
- Device Type
- Request Type
- Customer Address
- Supporting Document

These values are stored temporarily and used in later actions.

---

## Step 3 – Create Database Record

Flow Designer creates a new record in the custom Network Database table.

The catalog variables are mapped to their corresponding database fields.

This creates a permanent record for tracking the request.

---

## Step 4 – Request Approval

After the database record is created, the flow sends the request for approval.

The flow waits until an approval decision is received before continuing.

Possible outcomes:

- Approved
- Rejected

---

## Step 5 – Approval Decision

### Approved

If the request is approved:

- Continue workflow
- Send email notification
- Update request status

### Rejected

If the request is rejected:

- Update request status
- End the workflow

---

## Step 6 – Email Notification

For approved requests, Flow Designer sends an email notification to the relevant user.

The notification confirms that the request has been approved and is ready for fulfillment.

---

## Step 7 – Update Database

The final step updates the custom Network Database record.

Typical status values include:

- Pending Approval
- Approved
- Rejected
- Completed

This keeps the request information synchronized with the workflow.

---

# Flow Inputs

The flow receives information from the Service Catalog, including:

- Request Number
- User Name
- Email ID
- Phone Number
- Device Type
- Request Type
- Customer Address
- Supporting Document

---

# Flow Outputs

After execution, the flow produces:

- Custom Network Database record
- Approval record
- Email notification
- Updated request status

---

# Error Handling

The current implementation focuses on the standard request lifecycle.

Potential enhancements include:

- Validation for missing required information
- Exception handling for failed record creation
- Notification retries
- Error logging
- Flow execution monitoring

---

# Benefits of the Automation

Using Flow Designer provides several advantages:

- Reduces manual effort
- Standardizes request processing
- Improves consistency
- Simplifies maintenance
- Provides a visual workflow
- Reduces the need for scripting

---

# Learning Outcomes

While building this workflow, I learned how to:

- Configure Flow Designer triggers
- Retrieve catalog variables
- Map variables to database fields
- Create records automatically
- Configure approval actions
- Send email notifications
- Update records during workflow execution

---

# Conclusion

Flow Designer is the core automation component of this application. It connects the Service Catalog, custom database, approvals, and notifications into a single automated workflow, enabling consistent and efficient processing of network requests.