# Interview Notes

## Project Summary

Automated Network Request Management is a custom ServiceNow scoped application developed to automate the submission, approval, and tracking of network service requests.

The application uses native ServiceNow capabilities such as Service Catalog, Flow Designer, Approval Workflows, Email Notifications, and a Custom Table to automate the complete request lifecycle.

---

# Business Problem

Many organizations process network-related requests manually through emails or spreadsheets.

This approach often leads to:

- Delayed approvals
- Poor request tracking
- Manual data entry
- Lack of visibility
- Communication delays

The objective of this project was to automate this process using ServiceNow.

---

# Why did you build a custom table?

Although ServiceNow stores requests in standard tables like Request (REQ) and Requested Item (RITM), I created a custom table to store business-specific information related to network requests.

Benefits include:

- Centralized request tracking
- Custom fields tailored to the business process
- Easier reporting
- Separation from standard platform data
- Better flexibility for future enhancements

---

# Why did you use Flow Designer?

Flow Designer provides a low-code approach to workflow automation.

It allows business logic to be implemented visually without writing large amounts of server-side code.

Advantages include:

- Easier maintenance
- Better readability
- Faster development
- Native integration with ServiceNow components

---

# What happens after the user submits the catalog item?

The workflow is:

1. User submits the request.
2. Flow Designer is triggered.
3. Catalog variables are retrieved.
4. A record is created in the custom Network Database.
5. Approval is requested.
6. Email notification is sent after approval.
7. Request status is updated.

---

# Why use Catalog Variables?

Catalog variables collect user input required for processing the request.

Examples include:

- User information
- Device type
- Network request type
- Customer address
- Supporting document

These values are passed directly to Flow Designer for automation.

---

# How does Flow Designer access catalog variables?

Flow Designer automatically receives the submitted catalog item as input.

The required catalog variables are referenced within flow actions and mapped to fields in the custom table.

---

# How is approval handled?

The application uses a single-stage approval process.

The workflow pauses until an approval decision is made.

- Approved → workflow continues
- Rejected → workflow ends after updating the request status

---

# What notifications are sent?

The application sends email notifications after successful approval.

These notifications inform the requester about the progress of their request.

---

# What security measures are implemented?

The project uses ACLs (Access Control Lists) to restrict access to application data.

This ensures that only authorized users can view or modify records.

---

# Challenges Faced

During development, I encountered challenges such as:

- Mapping catalog variables to table fields
- Understanding Flow Designer data pills
- Configuring approval actions
- Testing the complete workflow
- Organizing the scoped application structure

These challenges helped me understand how different ServiceNow components interact.

---

# What did you learn?

This project helped me gain practical experience with:

- Scoped Application Development
- Service Catalog
- Catalog Variables
- Flow Designer
- Approval Workflows
- Email Notifications
- Custom Tables
- ACLs
- End-to-End Process Automation

---

# Future Improvements

If I continue developing this application, I would add:

- Multi-level approval workflows
- SLA management
- Automatic assignment rules
- Reporting dashboards
- REST API integration
- Mobile-friendly request experience
- Audit history and analytics

---

# One-Minute Project Explanation

"I built a custom ServiceNow application called Automated Network Request Management to automate the lifecycle of network service requests.

Users submit requests through a Service Catalog item. Flow Designer automatically retrieves the submitted information, creates a record in a custom table, routes the request for approval, sends email notifications, and updates the request status throughout its lifecycle.

The project helped me gain hands-on experience with scoped application development, Flow Designer, approvals, custom tables, and workflow automation while following ServiceNow best practices."

---

# Key ServiceNow Concepts Demonstrated

- Scoped Applications
- Service Catalog
- Catalog Variables
- Flow Designer
- Record Creation
- Approval Actions
- Email Notifications
- Custom Tables
- ACLs
- Workflow Automation

---

# Interview Tips

When discussing this project:

- Explain the business problem before describing the solution.
- Walk through the workflow step by step.
- Explain why you chose native ServiceNow features instead of custom scripting.
- Be honest about the project's scope and future enhancements.
- Highlight what you learned during development rather than claiming enterprise-level complexity.

---

# Conclusion

This project demonstrates the ability to design, build, test, and document a complete ServiceNow application using core platform capabilities.

More importantly, it shows an understanding of how multiple ServiceNow components work together to solve a real business problem.