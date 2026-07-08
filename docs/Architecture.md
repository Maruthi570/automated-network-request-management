# Application Architecture

## Overview

The Automated Network Request Management application follows a simple workflow-driven architecture using native ServiceNow components.

The application starts with a user submitting a request through the Service Catalog. Flow Designer then processes the request, creates a record in a custom database table, routes it for approval, sends notifications, and updates the request status.

The design focuses on automation, maintainability, and using out-of-the-box ServiceNow capabilities wherever possible.

---

# Architecture Diagram

```text
                     +----------------------+
                     |        User          |
                     +----------+-----------+
                                |
                                |
                                v
                  +----------------------------+
                  |   Service Catalog Item     |
                  | Network Request Management |
                  +-------------+--------------+
                                |
                                |
                                v
                    +------------------------+
                    |   Catalog Variables    |
                    +-----------+------------+
                                |
                                |
                                v
                    +------------------------+
                    |     Flow Designer      |
                    +-----------+------------+
                                |
        ---------------------------------------------------
        |                  |                  |            |
        v                  v                  v            v
 Retrieve Variables   Create Record     Approval     Email Notification
        |                  |                  |            |
        ---------------------------------------------------
                                |
                                v
                  +----------------------------+
                  | Custom Network Database    |
                  +-------------+--------------+
                                |
                                |
                                v
                    Request Tracking & Updates
```

---

# Application Components

## 1. Service Catalog

The Service Catalog provides the interface through which users submit network-related requests.

Responsibilities:

- Collect user information
- Validate required fields
- Submit request to the platform

---

## 2. Catalog Variables

Catalog Variables capture all information required to process a network request.

Examples include:

- User Name
- Email
- Phone Number
- Device Type
- Request Type
- Customer Address
- Supporting Document

These variables become available to Flow Designer after submission.

---

## 3. Flow Designer

Flow Designer is the automation engine of the application.

Its responsibilities include:

- Triggering when a catalog item is ordered
- Reading submitted catalog variables
- Creating records in the custom table
- Initiating the approval process
- Sending email notifications
- Updating request status

No custom scripting is required for the core workflow.

---

## 4. Approval Process

Before fulfillment, requests are routed for approval.

The approval step ensures that only authorized requests continue through the workflow.

Depending on the approval outcome, the request status is updated accordingly.

---

## 5. Email Notifications

Email notifications keep users informed during the request lifecycle.

Typical notification events include:

- Request approved
- Request completed

---

## 6. Custom Network Database

A custom table stores all submitted requests.

Benefits include:

- Centralized request tracking
- Easier reporting
- Historical record management
- Separation from standard catalog request data

---

# Data Flow

The overall data flow is shown below.

```text
User Input
      │
      ▼
Catalog Variables
      │
      ▼
Flow Designer
      │
      ▼
Custom Network Database
      │
      ▼
Approval Process
      │
      ▼
Status Updates
      │
      ▼
Email Notification
```

---

# Design Decisions

The application was intentionally designed using native ServiceNow capabilities instead of custom scripting.

This approach provides several advantages:

- Easier maintenance
- Better readability
- Faster development
- Improved scalability
- Alignment with ServiceNow best practices

---

# Summary

The architecture demonstrates how multiple ServiceNow platform components can work together to automate a business process.

By combining Service Catalog, Flow Designer, approvals, notifications, and a custom table, the application provides an end-to-end solution for managing network requests.