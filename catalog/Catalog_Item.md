# Network Request Management Catalog Item

## Overview

The **Network Request Management** catalog item provides a simple interface for users to submit network-related service requests.

Instead of contacting the IT team through emails or phone calls, users can submit their requests directly from the ServiceNow Service Catalog. Once submitted, the request is automatically processed by Flow Designer.

---

# Purpose

The catalog item standardizes the process of requesting network-related services while reducing manual effort and improving request tracking.

Typical requests include:

- New network connection
- Network relocation
- Device network configuration

---

# Catalog Item Details

| Property | Value |
|----------|-------|
| Catalog Item Name | Network Request Management |
| Catalog | Service Catalog |
| Type | Catalog Item |
| Availability | End Users |
| Application | Automated Network Request Management |

---

# User Input

The catalog item collects all information required to process a network request.

Examples include:

- Requester Information
- Contact Details
- Network Request Type
- Customer Address
- Device Information
- Supporting Documents

These values are passed to Flow Designer after submission.

---

# Workflow Integration

After the user clicks **Order Now**, the following actions occur automatically:

1. Catalog request is created.
2. Flow Designer is triggered.
3. Catalog variables are retrieved.
4. A record is created in the custom Network Database.
5. Approval is requested.
6. Email notification is sent after approval.
7. Request status is updated.

---

# Business Benefits

Using a Service Catalog item provides several advantages:

- Standardized request submission
- Improved data quality
- Reduced manual work
- Better request tracking
- Consistent user experience
- Faster request processing

---

# Key Learning Outcomes

Through creating this catalog item, I learned how to:

- Create Service Catalog items
- Configure catalog item properties
- Design user-friendly request forms
- Connect catalog items with Flow Designer
- Capture user input through catalog variables

---

# Summary

The Network Request Management catalog item serves as the entry point for the entire application. It collects user information, initiates the automated workflow, and provides a consistent method for submitting network-related requests.