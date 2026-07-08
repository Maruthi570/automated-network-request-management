# Update Set README

## Update Set Information

| Property | Value |
|----------|-------|
| **Project** | Automated Network Request Management |
| **Update Set Type** | Application Enhancement |
| **Platform** | ServiceNow |
| **Developer** | Maruthi |
| **Version** | 1.0 |
| **Status** | Stable |

---

# Overview

This update set automates the complete lifecycle of network device requests submitted through the Service Catalog.

The automation eliminates manual processing by creating a network request record, routing the request for manager approval, and notifying the requester based on the approval outcome.

---

# Features Included

- Service Catalog Network Request
- Flow Designer automation
- Manager approval workflow
- Automatic Network Request record creation
- Email notifications
- Approval-based decision logic
- Request tracking

---

# Components Included

## Flow Designer

**Flow Name**

Network Request

### Actions

1. Get Catalog Variables
2. Create Record
3. Ask For Approval
4. If (Approval Decision)
5. Send Email

---

## Catalog Item

Network Request

---

## Custom Tables

- Network Request

---

## Flow Logic

```
Catalog Request Submitted
        │
        ▼
Get Catalog Variables
        │
        ▼
Create Network Request Record
        │
        ▼
Manager Approval
        │
   ┌────┴────┐
Approved   Rejected
   │           │
   ▼           ▼
Email       Email
Notification Notification
```

---

# Deployment Prerequisites

Before committing this update set, ensure the following:

- Flow Designer is enabled
- Service Catalog is installed
- Notification Engine is active
- Approval Engine is enabled
- Target instance contains required users/groups
- Custom application scope exists

---

# Deployment Steps

1. Retrieve the Update Set.
2. Preview the Update Set.
3. Resolve preview issues (if any).
4. Commit the Update Set.
5. Verify all components were installed successfully.
6. Publish the Flow (if required).
7. Perform end-to-end testing.

---

# Testing Checklist

- Submit a Network Request from Service Catalog.
- Verify catalog variables are captured.
- Verify a Network Request record is created.
- Verify approval is sent to the manager.
- Approve the request.
- Verify approval email is received.
- Reject another request.
- Verify rejection email is received.
- Verify request record status updates correctly.

---

# Expected Flow Execution

1. User submits Network Request.
2. Flow starts automatically.
3. Catalog variables are extracted.
4. Network Request record is created.
5. Manager approval is requested.
6. Flow waits for approval.
7. Decision is evaluated.
8. Appropriate email notification is sent.
9. Flow completes successfully.

---

# Known Limitations

- Single-level approval only.
- No escalation mechanism.
- No SLA implementation.
- No CMDB validation.
- No asset reservation.
- No automatic fulfillment tasks.

---

# Rollback

If rollback is required:

1. Back out the committed Update Set (if available).
2. Delete the imported Flow.
3. Delete associated custom records.
4. Republish previous flow version if applicable.

---

# Validation

After deployment verify:

- Flow is Active.
- Catalog Item is available.
- Emails are configured.
- Approval activity functions correctly.
- Record creation succeeds without errors.

---

# Version History

| Version | Date | Changes |
|----------|------|---------|
| 1.0 | Initial Release | Initial implementation of Automated Network Request Management |

---

# Notes

This update set was developed as part of the **Automated Network Request Management** project to demonstrate ServiceNow Flow Designer automation, Service Catalog integration, approval workflows, and automated notifications.