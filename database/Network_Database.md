# Network Database

## Overview

The **Network Database** is a custom ServiceNow table created to store and manage all submitted network requests.

Instead of relying only on the standard Request (REQ) and Requested Item (RITM) records, this table provides a centralized location for storing business-specific information related to network requests.

Each submitted request creates a new record in this table through Flow Designer.

---

# Purpose

The Network Database serves as the application's primary data repository.

Its responsibilities include:

- Storing request information
- Tracking request status
- Maintaining request history
- Supporting approval workflows
- Providing a single location for request management

---

# Data Flow

```text
User
   │
   ▼
Service Catalog
   │
   ▼
Flow Designer
   │
   ▼
Create Record
   │
   ▼
Network Database
```

---

# Information Stored

The table stores information such as:

- Request Number
- Requested For
- User Name
- Email Address
- Phone Number
- Request Type
- Customer Address
- Device Type
- Supporting Document
- Assignment Group
- Assigned To
- Work Status
- Created Date

---

# Record Creation

A new record is automatically created when:

1. A user submits the Network Request Management catalog item.
2. Flow Designer is triggered.
3. Catalog variables are mapped to the corresponding table fields.
4. The record is inserted into the Network Database.

No manual data entry is required.

---

# Status Tracking

The table is used to track the progress of every request.

Typical status values include:

- Pending Approval
- Approved
- Rejected
- In Progress
- Completed

These values are updated automatically during workflow execution.

---

# Relationship with Other Components

The Network Database works together with several ServiceNow components.

| Component | Purpose |
|-----------|---------|
| Service Catalog | Collects request information |
| Catalog Variables | Provides input data |
| Flow Designer | Creates and updates records |
| Approval Workflow | Controls request authorization |
| Email Notifications | Keeps users informed |

---

# Benefits

Using a custom table provides several advantages.

- Centralized data storage
- Easier request tracking
- Better reporting capabilities
- Business-specific fields
- Improved maintainability
- Clear separation from standard ServiceNow tables

---

# Learning Outcomes

While developing this table, I learned how to:

- Create custom tables
- Design table schemas
- Create custom fields
- Store business-specific data
- Integrate tables with Flow Designer
- Track request lifecycle information

---

# Summary

The Network Database acts as the central repository for the application. It stores every submitted request and supports the automation workflow by maintaining request information throughout its lifecycle.