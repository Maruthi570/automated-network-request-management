# Approval Process

## Overview

The approval process ensures that submitted network requests are reviewed before they proceed further in the workflow.

After a user submits a request through the Service Catalog, Flow Designer automatically creates a record in the custom Network Database and initiates the approval step.

Only approved requests continue through the remaining stages of the workflow.

---

# Approval Workflow

```text
User Submits Request
          │
          ▼
Flow Designer Starts
          │
          ▼
Create Network Database Record
          │
          ▼
Send Approval Request
     │              │
 Approved       Rejected
     │              │
     ▼              ▼
Send Email     Update Status
     │              │
     └──────┬───────┘
            │
            ▼
      End Workflow
```

---

# Approval Sequence

### Step 1 – Request Submission

The user submits a Network Request through the Service Catalog.

This action automatically triggers the Flow Designer workflow.

---

### Step 2 – Database Record Creation

Flow Designer creates a new record in the custom Network Database.

The record initially represents a newly submitted request awaiting approval.

---

### Step 3 – Approval Request

Flow Designer sends the request for approval.

The workflow pauses until an approval decision is received.

---

### Step 4 – Decision

The approver reviews the request and chooses one of the following actions:

- Approve
- Reject

---

## Approved Path

When the request is approved:

- The workflow resumes.
- An email notification is sent.
- The request status is updated.
- The request proceeds for fulfillment.

---

## Rejected Path

When the request is rejected:

- The request status is updated.
- The workflow ends.
- No additional processing occurs.

---

# Status Flow

```text
Submitted
      │
      ▼
Pending Approval
      │
      ▼
Approved / Rejected
      │
      ▼
Completed
```

---

# Benefits of the Approval Process

The approval step helps ensure that:

- Requests are reviewed before processing.
- Unauthorized requests are prevented.
- A consistent approval process is followed.
- Request status can be tracked throughout the workflow.

---

# Current Implementation

The current version of the project includes:

- Single-stage approval
- Automatic workflow continuation after approval
- Automatic status updates
- Email notification after approval

---

# Possible Future Enhancements

Future versions of the application could include:

- Manager-based approvals
- Multi-level approval workflows
- Approval reminders
- Automatic escalation
- Approval history tracking
- SLA-based approvals

---

# Learning Outcomes

While implementing the approval process, I learned how to:

- Configure approval actions in Flow Designer
- Pause and resume workflow execution
- Handle approval outcomes
- Update records based on approval decisions
- Integrate approvals with notifications

---

# Summary

The approval process is an important part of the application's workflow. It ensures that every network request is reviewed before further processing while keeping users informed through automated status updates and notifications.