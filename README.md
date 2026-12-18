# ServiceNow Campus IT Helpdesk

A campus-focused IT support ticket management application built on the ServiceNow platform. The project demonstrates how ServiceNow configuration capabilities can be used to organise support requests, present ticket information, guide users through forms, and separate student and administrator access.

> **Project documentation:** This repository contains the project overview and implementation documentation. The application was configured on the ServiceNow platform, so the implementation is primarily represented by platform configuration rather than a conventional source-code project.

## 1. Project Overview

Students at a college may experience IT-related issues and need a consistent way to raise and track support requests. Handling requests informally can make it difficult to organise tickets and provide administrators with a clear view of reported issues.

The Campus IT Helpdesk project addresses this by providing a central ticket-management workflow in ServiceNow. Students can submit support requests, while administrators can review and manage the requests through the platform.

## 2. Objectives

- Provide a central place to record campus IT support requests.
- Organise ticket information in a structured custom table.
- Use forms and list views to make ticket information easier to enter and review.
- Apply UI Policies to control form behaviour.
- Use Business Rules for server-side ticket-related automation.
- Use UI Actions to provide context-specific actions in the interface.
- Separate student and administrator access through roles.

## 3. Platform and Features Used

| ServiceNow capability | How it is used in the project |
|---|---|
| Custom Table | Stores campus IT support ticket records. |
| Forms | Provides an interface for entering and viewing ticket details. |
| List Views | Displays ticket records in an organised, tabular view. |
| UI Policies | Controls field behaviour on forms, such as visibility, mandatory status, or read-only behaviour where configured. |
| Business Rules | Supports automated processing of ticket records based on configured conditions. |
| UI Actions | Provides additional actions in the ServiceNow interface. |
| Roles and Access | Distinguishes student-facing access from administrator capabilities. |

## 4. User Roles

### Student

The student role represents a campus user who raises an IT support request and interacts with the ticket information made available to students.

### Administrator

The administrator role represents support personnel who review and manage campus IT tickets. Administrative access is separated from the student experience through role-based access configuration.

> The exact table/field names and the detailed permissions depend on the configuration in the ServiceNow instance. They are intentionally not guessed in this document.

## 5. Functional Areas

### 5.1 Ticket Data Management

A custom Campus Ticket table is used to store support request records in a structured format. This provides a central data source for the ticket forms and list views.

### 5.2 Forms and List Views

Forms provide the record-level interface for entering or reviewing ticket information. List views provide an organised overview of multiple ticket records, making it easier for authorised users to review requests.

### 5.3 UI Policies

UI Policies are used to control the behaviour of form fields based on configured conditions. Depending on the policy configuration, this can include making fields visible, mandatory, or read-only.

### 5.4 Business Rules

Business Rules provide server-side logic that runs when specified record operations or conditions occur. In this project, they support ticket-related process automation. The specific rule conditions and actions should be documented from the actual instance configuration.

### 5.5 UI Actions

UI Actions add context-specific actions to the ServiceNow interface. They help users perform supported ticket operations from the relevant form or list context.

### 5.6 Role-Based Access

Separate Student and Admin roles are used to distinguish user capabilities. Access should be configured and tested so that each role can access only the records and operations intended for it.

## 6. High-Level Workflow

1. A student accesses the campus IT helpdesk experience.
2. The student enters the available support-request information through the ticket form.
3. The request is stored as a record in the custom Campus Ticket table.
4. Configured UI Policies guide the form experience.
5. Configured Business Rules perform the ticket-related automation defined in the instance.
6. An administrator reviews ticket records through the relevant list and form views.
7. Available UI Actions support the administrative operations configured for the project.

This workflow is a high-level description of the project. The exact sequence and available actions should match the final ServiceNow instance configuration.

## 7. Conceptual Architecture

```text
Student / Administrator
          |
          v
 ServiceNow User Interface
      |           |
      v           v
    Forms      List Views
      |           |
      +-----+-----+
            |
            v
  Custom Campus Ticket Table
            |
      +-----+------+
      |            |
      v            v
 UI Policies   Business Rules
      |
      v
   UI Actions

Role-based access distinguishes Student and Admin capabilities.
```

The diagram is conceptual: UI Policies, Business Rules, UI Actions, and access controls operate in their respective ServiceNow platform layers and are not necessarily executed as a single linear chain.

## 8. Testing Checklist

Use this checklist when validating the project in the ServiceNow instance. Mark an item complete only after testing it.

- [ ] Confirm the custom Campus Ticket table is available.
- [ ] Confirm an authorised student can access the intended ticket form.
- [ ] Submit a sample ticket and verify that its record is saved.
- [ ] Confirm the ticket appears in the appropriate list view.
- [ ] Verify each configured UI Policy under its relevant conditions.
- [ ] Verify each Business Rule using the record operation and condition for which it was designed.
- [ ] Verify each UI Action from its intended form or list context.
- [ ] Confirm the Student role cannot access administrator-only capabilities.
- [ ] Confirm the Admin role can access the intended ticket-management capabilities.
- [ ] Check that unauthorised users cannot access restricted records or operations.

## 9. Skills Demonstrated

- ServiceNow platform configuration
- Custom tables and form configuration
- List layouts and record management
- UI Policies
- Business Rules
- UI Actions
- Role-based access concepts
- IT service management workflow concepts

## 10. Repository Contents

```text
servicenow-campus-it-helpdesk/
├── README.md
└── docs/
    └── (optional screenshots and supporting documentation)
```

Because the project was primarily configured within ServiceNow, this repository documents the solution rather than presenting it as a standalone application with source files. If screenshots are added, remove or mask personal information, instance URLs, internal identifiers, and any other sensitive data before publishing.

## 11. Future Enhancements

The following are possible improvements and should be treated as future work unless they have already been implemented:

- Add a Service Catalog item for submitting IT support requests.
- Define a clear ticket lifecycle with agreed states and transition rules.
- Add notifications for ticket creation and status changes.
- Create reports or dashboards for ticket volume and status.
- Add assignment groups and a structured assignment process.
- Document the exact table schema, Business Rule logic, UI Policy conditions, and role permissions.

## 12. Conclusion

The ServiceNow Campus IT Helpdesk demonstrates the use of core ServiceNow configuration features to support a structured campus IT ticket-management process. It brings together a custom table, forms, list views, UI Policies, Business Rules, UI Actions, and separate Student and Admin roles in one platform-based project.

---

**Project type:** ServiceNow configuration project  
**Platform:** ServiceNow  
**Primary use case:** Campus IT support ticket management
