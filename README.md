# 🚀 Automated Network Request Management

> A ServiceNow portfolio project that automates the lifecycle of network service requests using **Service Catalog**, **Flow Designer**, **Approvals**, **Email Notifications**, and a **Custom Database**.

![Platform](https://img.shields.io/badge/Platform-ServiceNow-81B5A1?style=for-the-badge)
![Project](https://img.shields.io/badge/Project-Portfolio-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

---

## 📌 Project Summary

| Category | Details |
|----------|---------|
| Platform | ServiceNow |
| Application Type | Scoped Application |
| Catalog Item | Network Request Management |
| Workflow | Flow Designer |
| Database | Custom Network Table |
| Approval | Single Stage |
| Status | Completed |

---

## 📖 About the Project

While learning ServiceNow, I wanted to build a project that combined multiple platform features into a complete business workflow instead of learning each feature separately.

I chose a **Network Request Management** application because it covers several core ServiceNow concepts, including **Service Catalog**, **Flow Designer**, **Approvals**, **Email Notifications**, and **Custom Tables**.

The application allows users to submit network-related requests through a catalog item. Once submitted, the request is processed automatically, stored in a custom table, routed for approval, and updated throughout its lifecycle.

The goal of this project was not only to automate a common IT process but also to gain practical experience building an end-to-end ServiceNow application.

---

## 🎯 Objectives

- Build a complete scoped ServiceNow application
- Automate network request submission
- Learn Flow Designer through a real use case
- Implement approval-based workflows
- Store request data in a custom table
- Reduce manual processing
- Improve request tracking

---

## ✨ Features

- Custom Scoped Application
- Service Catalog Item
- Catalog Variables
- Flow Designer Automation
- Approval Workflow
- Email Notifications
- Custom Network Database
- Automatic Record Creation
- Request Status Tracking
- End-to-End Request Automation

---

## 🏗 Application Architecture

```text
                    User
                      │
                      ▼
         Service Catalog Item
                      │
                      ▼
           Network Request Form
                      │
                      ▼
             Submit Request
                      │
                      ▼
          Flow Designer Triggered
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
      Approved         Rejected
              │             │
              ▼             ▼
        Send Email     Update Status
              │
              ▼
   Update Network Database Record
              │
              ▼
       Request Fulfillment
```

---

## 🔄 Workflow

### Step 1

The user opens the **Network Request Management** catalog item.

### Step 2

The request form is completed with information such as:

- Opened On Behalf Of
- User Name
- Email ID
- Phone Number
- Proof of Document
- Network Connection / Relocation
- Customer Address
- Device Type
- Additional Information

### Step 3

The request is submitted through the Service Catalog.

### Step 4

Flow Designer starts automatically.

### Step 5

The submitted catalog variables are retrieved.

### Step 6

A new record is created in the custom **Network Database** table.

### Step 7

The request is routed for approval.

### Step 8

If approved:

- Email notification is sent.
- Request status is updated.

If rejected:

- The request status is updated accordingly.

### Step 9

The request proceeds for fulfillment.

---

## 📋 Catalog Variables

| Variable | Purpose |
|----------|---------|
| Opened On Behalf Of | Requester |
| User Name | Employee Name |
| Proof of Document | Supporting Document |
| Email ID | Contact Email |
| Phone Number | Contact Number |
| Network Connection / Relocation | Request Type |
| Customer Address | Installation Address |
| Device Type | Requested Device |
| Additional Information | Remarks |

---

## 🗄 Custom Network Database

A custom table is used to store and manage every submitted network request.

The table contains information such as:

- Request Number
- Requested For
- Customer Address
- Device Details
- Supporting Document
- Assignment Group
- Assigned To
- Work Status
- Created Date

This table serves as the central location for tracking request progress throughout the workflow.

---

## 🛠 Technologies Used

- ServiceNow
- Service Catalog
- Flow Designer
- Approval Engine
- Email Notifications
- Custom Tables
- Catalog Variables
- Scoped Applications

---

## 📁 Project Structure

```text
automated-network-request-management
│
├── catalog
│   ├── Catalog_Item.md
│   └── Variables.md
│
├── database
│   ├── Network_Database.md
│   └── Table_Design.md
│
├── docs
│   ├── Architecture.md
│   ├── Flow_Designer.md
│   ├── Future_Enhancements.md
│   ├── Installation.md
│   ├── Interview_Notes.md
│   ├── Project_Overview.md
│   └── Testing.md
│
├── flow
│   ├── Approval_Process.md
│   └── Flow_Logic.md
│
├── screenshots
│
├── update-set
│
├── README.md
├── LICENSE
└── .gitignore
```

---

## 📸 Screenshots

The project includes screenshots of:

- Application
- Service Catalog Item
- Flow Designer
- Network Database
- Request Submission
- Approval Process

> Screenshots are available in the `screenshots` folder.

---

## 🎯 Skills Demonstrated

Through this project I gained practical experience with:

- Scoped Application Development
- Service Catalog Development
- Catalog Variables
- Flow Designer
- Approval Workflows
- Email Notifications
- Custom Table Design
- Request Automation
- Data Mapping
- Update Set Deployment

---

## 💬 What I Learned

Building this project helped me understand how different ServiceNow components work together to automate a business process.

Some of the key concepts I learned include:

- Designing Service Catalog items
- Creating custom application tables
- Building workflows with Flow Designer
- Mapping catalog variables to table fields
- Configuring approval activities
- Sending automated email notifications
- Managing the complete lifecycle of a request

---

## 🚀 Future Enhancements

Some improvements I would like to add in the future include:

- Multi-level approval workflows
- Automatic assignment rules
- SLA tracking
- Reporting dashboards
- Dynamic Catalog UI Policies
- REST API integration

---

## ⚙ Installation

This repository is intended for learning and portfolio purposes.

To recreate the project:

1. Create a ServiceNow Personal Developer Instance (PDI).
2. Create a scoped application.
3. Create the custom Network Database table.
4. Create the Service Catalog item and variables.
5. Build the Flow Designer workflow.
6. Configure email notifications.
7. Test the complete request lifecycle.

---

## 👨‍💻 Author

**Maruthi**

GitHub: https://github.com/Maruthi570

---

## 📄 License

This project is licensed under the **MIT License**.

Feel free to use this project for learning and educational purposes.