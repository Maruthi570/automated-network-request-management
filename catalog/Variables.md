# Catalog Variables

## Overview

The **Network Request Management** catalog item uses multiple catalog variables to collect all information required to process a network request.

These variables are submitted by the user and later accessed by Flow Designer to create records, request approvals, and update the request lifecycle.

---

# Variable List

| Variable | Type | Mandatory | Purpose |
|----------|------|-----------|---------|
| Opened On Behalf Of | Reference (User) | Yes | Person requesting the service |
| User Name | Single Line Text | Yes | Name of the requester |
| Proof of Document | Attachment | No | Supporting document for verification |
| Email ID | Email | Yes | Contact email address |
| Phone Number | String | Yes | Contact phone number |
| New Connection or Relocation | Multiple Choice | Yes | Specifies the type of network request |
| Customer Address | Multi Line Text | Yes | Installation or relocation address |
| Device Type | Select Box | Yes | Device requiring network access |
| Additional Information | Multi Line Text | No | Additional remarks or comments |

---

# Variable Description

## Opened On Behalf Of

Allows users to submit a request for another employee.

**Type:** Reference (User)

---

## User Name

Stores the name of the requester.

**Type:** Single Line Text

---

## Proof of Document

Allows users to attach supporting documents if required.

Examples:

- Identity Proof
- Company ID
- Authorization Document

**Type:** Attachment

---

## Email ID

Stores the user's email address for communication and notifications.

**Type:** Email

---

## Phone Number

Stores the contact number of the requester.

**Type:** String

---

## New Connection or Relocation

Determines the type of network request.

Available options:

- New Network Connection
- Network Relocation

**Type:** Multiple Choice

---

## Customer Address

Stores the address where the network service is required.

**Type:** Multi Line Text

---

## Device Type

Specifies the device that requires network connectivity.

Example values:

- Laptop
- Desktop
- Printer
- Other

**Type:** Select Box

---

## Additional Information

Allows users to provide any extra details related to the request.

This field is optional.

**Type:** Multi Line Text

---

# Variable Usage in Flow Designer

Once the request is submitted, Flow Designer retrieves the catalog variables and uses them to:

- Create a record in the custom Network Database
- Populate database fields
- Send approval requests
- Generate email notifications
- Update request status

---

# Validation

The catalog form validates mandatory fields before allowing submission.

Examples include:

- User Name
- Email ID
- Phone Number
- Request Type
- Customer Address
- Device Type

This helps ensure that all required information is available for processing the request.

---

# Learning Outcomes

While creating the catalog variables, I learned how to:

- Create different variable types
- Configure mandatory fields
- Use reference variables
- Use choice and select box variables
- Capture structured user input
- Pass catalog variables to Flow Designer

---

# Summary

The catalog variables form the foundation of the request submission process. They ensure that all necessary information is collected from the user and made available for automation through Flow Designer.