# Project Overview

## Introduction

Automated Network Request Management is a custom ServiceNow scoped application developed to automate the submission, approval, and tracking of enterprise network requests.

The project was built as a portfolio application to gain practical experience with ServiceNow development by combining multiple platform capabilities into a single end-to-end workflow.

Instead of processing requests manually through emails or spreadsheets, users can submit requests through a Service Catalog item. The application then automatically creates a database record, routes the request for approval, sends notifications, and updates the request status throughout its lifecycle.

---

# Business Problem

Organizations often receive requests for network-related services such as:

- New network connections
- Network relocation
- Device network configuration
- Customer network provisioning

When these requests are handled manually, common challenges include:

- Delayed approvals
- Manual data entry
- Poor request visibility
- Inconsistent tracking
- Increased administrative effort

This application addresses these challenges by automating the complete request lifecycle within ServiceNow.

---

# Project Goals

The primary goals of this project were to:

- Learn ServiceNow application development
- Build a scoped application
- Design a Service Catalog item
- Automate workflows using Flow Designer
- Implement approval processes
- Store request information in a custom database
- Improve request tracking through automation

---

# Key Components

The application consists of the following major components:

## Service Catalog

Provides a user-friendly interface for submitting network requests.

## Catalog Variables

Collects all required request information from the user.

Examples include:

- User Name
- Email
- Phone Number
- Device Type
- Network Connection Type
- Customer Address
- Supporting Document

## Flow Designer

Automates the business process after a request is submitted.

Responsibilities include:

- Reading catalog variables
- Creating database records
- Sending approval requests
- Sending email notifications
- Updating request status

## Approval Workflow

Routes submitted requests for approval before fulfillment.

## Custom Network Database

Stores all request information in a centralized custom table for future tracking and reporting.

---

# Project Workflow

1. User opens the Network Request Management catalog item.
2. User fills in the request form.
3. Request is submitted.
4. Flow Designer is triggered.
5. Catalog variables are retrieved.
6. A record is created in the custom Network Database.
7. Approval is requested.
8. Email notification is sent after approval.
9. Request status is updated.

---

# Technologies Used

- ServiceNow
- Scoped Applications
- Service Catalog
- Catalog Variables
- Flow Designer
- Approval Engine
- Email Notifications
- Custom Tables

---

# Learning Outcomes

Building this project helped me gain practical experience with:

- Designing Service Catalog applications
- Creating custom tables
- Configuring Flow Designer workflows
- Mapping catalog variables to database fields
- Working with approvals
- Automating request management processes
- Building an end-to-end ServiceNow application

---

# Conclusion

This project demonstrates the implementation of a complete request automation workflow using core ServiceNow platform capabilities.

It provided hands-on experience with application development, workflow automation, and request lifecycle management while reinforcing best practices in ServiceNow development.