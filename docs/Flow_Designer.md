# Flow Designer Documentation

## Overview

Flow Designer is the automation engine of the Automated Network Request Management application.

Whenever a user submits a **Network Request Management** catalog item, the flow is triggered automatically. It retrieves the submitted catalog variables, creates a record in the custom Network Database table, routes the request for approval, sends email notifications, and updates the request status.

The workflow eliminates manual processing and ensures that every request follows a consistent approval process.

---

# Flow Information

| Property | Value |
|----------|-------|
| Flow Name | Network Request Management |
| Type | Record-Triggered Flow |
| Trigger | Service Catalog Request Submission |
| Platform | ServiceNow Flow Designer |
| Scope | Automated Network Request Management |

---

# Flow Trigger

The flow starts automatically when a user submits the **Network Request Management** catalog item from the Service Catalog.

Trigger Event:

```
Catalog Item Requested
```

Once the request is submitted, Flow Designer receives all catalog variables as inputs for further processing.

---

# Flow Execution

The flow executes the following actions in sequence.

---

## Step 1 – Trigger Flow

The user submits a network request through the Service Catalog.

Output:

- Request Number
- Requested For
- Catalog Variables

---

## Step 2 – Retrieve Catalog Variables

Flow Designer retrieves all submitted values.

Examples include:

- User Name
- Email ID
- Phone Number
- Customer Address
- Device Type
- Network Connection Type
- Supporting Document

These values are used throughout the workflow.

---

## Step 3 – Create Network Database Record

A new record is created in the custom Network Database table.

The record stores all relevant request information for future tracking.

Typical fields populated include:

- Request Number
- Requested For
- Device Type
- Customer Address
- Work Status
- Supporting Document

---

## Step 4 – Request Approval

After creating the database record, the flow sends the request for approval.

Purpose:

- Validate the request
- Ensure authorization before fulfillment
- Maintain approval history

The workflow pauses until an approval decision is received.

---

## Step 5 – Approval Decision

### Approved

If the request is approved:

- Email notification is sent.
- Request status is updated.
- Request proceeds for fulfillment.

### Rejected

If the request is rejected:

- Request status is updated.
- Workflow ends.

---

## Step 6 – Send Email Notification

When a request is approved, an email notification is sent to the appropriate user.

The notification confirms that the request has been approved and is moving forward.

---

## Step 7 – Update Network Database

The final step updates the custom Network Database table.

Possible status values include:

- Pending Approval
- Approved
- Rejected
- Completed

This ensures the latest request status is always available.

---

# Flow Diagram

```text
User submits request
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
     │             │
 Approved      Rejected
     │             │
     ▼             ▼
Send Email    Update Status
     │
     ▼
Update Database
     │
     ▼
End
```

---

# Inputs

The flow receives the following information from the Service Catalog.

- User Name
- Email ID
- Phone Number
- Customer Address
- Device Type
- Network Connection Type
- Supporting Document

---

# Outputs

The flow produces:

- Network Database Record
- Approval Record
- Email Notification
- Updated Request Status

---

# Benefits of Using Flow Designer

Flow Designer provides several advantages:

- Low-code workflow development
- Easy maintenance
- Visual workflow design
- Reduced scripting
- Faster development
- Better readability
- Native ServiceNow integration

---

# Key Learning Outcomes

While building this flow, I gained experience with:

- Flow Designer fundamentals
- Trigger configuration
- Catalog variable mapping
- Record creation
- Approval actions
- Email notifications
- Workflow sequencing

---

# Conclusion

Flow Designer serves as the central automation component of this application.

It coordinates the complete request lifecycle by connecting the Service Catalog, custom database, approval process, and notifications into a single automated workflow.