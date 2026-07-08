# Table Design

## Overview

The **Network Database** is a custom table created to store network request information submitted through the Service Catalog.

The table acts as the primary data store for the application and maintains the status of each request throughout its lifecycle.

The table is populated automatically by Flow Designer after a user submits a network request.

---

# Design Objectives

The table was designed to:

- Store all network request information in one place
- Maintain request status throughout processing
- Support approval workflows
- Reduce manual data entry
- Improve request tracking

---

# Table Information

| Property | Value |
|----------|-------|
| Table Type | Custom Table |
| Application | Automated Network Request Management |
| Scope | Scoped Application |
| Record Creation | Automated through Flow Designer |

---

# Field Design

The table contains business information captured from the Service Catalog.

| Field | Description |
|-------|-------------|
| Request Number | Unique identifier for each request |
| Requested For | User requesting the service |
| User Name | Name of the requester |
| Email ID | Contact email |
| Phone Number | Contact number |
| Request Type | New Connection or Relocation |
| Customer Address | Installation or relocation address |
| Device Type | Device requiring network access |
| Supporting Document | Uploaded document reference |
| Work Status | Current request status |
| Assignment Group | Team responsible for the request |
| Assigned To | Assigned technician |
| Created Date | Record creation timestamp |

> **Note:** Field names may vary depending on your ServiceNow implementation.

---

# Record Lifecycle

Each record passes through multiple stages during processing.

```text
Created
   │
   ▼
Pending Approval
   │
   ▼
Approved / Rejected
   │
   ▼
In Progress
   │
   ▼
Completed
```

---

# Record Creation Process

1. User submits the catalog item.
2. Flow Designer is triggered.
3. Submitted catalog variables are retrieved.
4. Flow Designer creates a new record.
5. The record is inserted into the Network Database table.
6. Status updates occur automatically as the workflow progresses.

---

# Relationships

The custom table interacts with the following ServiceNow components.

| Component | Relationship |
|-----------|--------------|
| Service Catalog | Source of user requests |
| Catalog Variables | Source of field values |
| Flow Designer | Creates and updates records |
| Approval Workflow | Updates approval status |
| Email Notifications | Informs users of status changes |

---

# Benefits of the Design

The custom table provides several advantages.

- Centralized request storage
- Easy request tracking
- Business-specific data model
- Better maintainability
- Improved reporting potential
- Separation from standard ServiceNow tables

---

# Future Improvements

Possible enhancements include:

- Additional status fields
- SLA tracking
- Approval history
- Audit trail
- Work notes
- Activity history
- Reporting fields

---

# Learning Outcomes

Designing the custom table helped me understand:

- Custom table creation
- Field selection
- Business data modeling
- Record lifecycle management
- Integration with Flow Designer
- Data organization within a scoped application

---

# Summary

The Network Database table forms the backbone of the application by storing all request information and supporting the complete request lifecycle from submission to completion.