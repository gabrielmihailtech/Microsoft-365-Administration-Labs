# **Lab 10 – Distribution Lists & Email Group Administration**

## **1. Scenario**

Contoso Engineering required several email communication solutions to improve internal and external communication across its departments.

The IT department received service requests involving distribution lists, sender restrictions, message approval, group membership and departmental collaboration.

The company also needed to ensure that employees received relevant communications while preventing unauthorised internal and external messages from being distributed.

## **2. Objectives**

- Understand the differences between Distribution Lists, Shared Mailboxes and Microsoft 365 Groups.
- Configure distribution group membership and ownership.
- Manage internal and external sender restrictions.
- Configure message approval and moderators.
- Apply the principle of least privilege.
- Understand Non-Delivery Reports (NDRs).
- Troubleshoot email distribution and permission-related incidents.

## **3. Environment and Tools**

- Microsoft 365 Admin Center
- Exchange Admin Center
- Exchange Online
- Microsoft Outlook
- Distribution Lists
- Microsoft 365 Groups

**Lab limitation:** This laboratory was conducted using simulated administrative interfaces, configurations and investigation results because tenant administrator access was unavailable. No changes were made to a live Microsoft 365 environment.

## **4. Tasks Performed**

### **4.1 Business Requirements Assessment**

Five service requests were reviewed to determine the appropriate Microsoft 365 communication solution or administrative setting.

| Request ID | Business requirement                                       | Appropriate solution                                   |
| ---------- | ---------------------------------------------------------- | ------------------------------------------------------ |
| REQ-101    | Company announcements requiring HR approval                | Distribution List with Message Approval and Moderators |
| REQ-102    | Centralised supplier correspondence                        | Shared Mailbox                                         |
| REQ-103    | External suppliers sending messages to a distribution list | Delivery Management                                    |
| REQ-104    | Shared documents, calendar and collaborative communication | Microsoft 365 Group                                    |
| REQ-105    | Restrict sending to authorised Finance employees           | Delivery Management and Allowed Senders                |

The exercise established the distinction between selecting a communication solution and configuring its administrative settings.

### **4.2 Distribution List Configuration**

A simulated distribution list named **Company Announcements** was introduced to support internal company communications.

The following configuration was established as the baseline for subsequent administrative tasks.

| Property            | Configuration                         |
| ------------------- | ------------------------------------- |
| Display name        | Company Announcements                 |
| Email address       | announcements\@contosoengineering.com |
| Owner               | Sarah Kelly                           |
| Members             | 120 employees                         |
| External senders    | Blocked                               |
| Delivery management | Internal only                         |
| Message approval    | Enabled                               |
| Moderator           | Sarah Kelly                           |

The distribution list was designed to deliver announcements to company employees while requiring approval before messages were distributed.

### **4.3 Distribution List Administration**

Four administrative requests were investigated against the existing configuration.

#### **Temporary Moderator Assignment**

Sarah Kelly was scheduled to take two weeks of annual leave. Robert was required to approve announcements during her absence.

**Selected action:** Assign Robert as a temporary Moderator without granting unnecessary group ownership privileges.

The additional permission should be reviewed and removed when no longer required.

#### **New Employee Membership**

Five new employees were not receiving company announcements because they had not been added to the distribution list.

**Selected action:** Add the five employees as group members.

The expected group membership increased from 120 to 125 employees.

#### **External Sender Request**

An external supplier requested permission to distribute advertisements to all company employees without an approved business justification.

**Selected action:** Reject the unauthorised request and maintain the existing internal-only delivery restrictions.

#### **Pending Announcement Approval**

Employees reported that announcements remained pending while Sarah was unavailable and the temporary Moderator assignment had not yet been implemented.

**Selected action:** Implement the authorised Moderator assignment and review pending announcements.

### **4.4 Administrative Roles and Settings**

The following distribution group responsibilities were reviewed.

| Role or setting     | Function                                                          |
| ------------------- | ----------------------------------------------------------------- |
| Owners              | Responsible for managing the group.                               |
| Members             | Receive messages distributed through the group.                   |
| Allowed Senders     | Identify who is permitted to send messages to a restricted group. |
| Moderators          | Approve or reject messages requiring approval.                    |
| Delivery Management | Controls sender restrictions, including external sender access.   |
| Message Approval    | Determines whether messages require approval before distribution. |

The exercise demonstrated that group membership, administrative ownership, sending authorisation and moderation are separate responsibilities.

## **5. Troubleshooting**

### **5.1 Finance Distribution List Investigation**

Several email delivery incidents were reported concerning the Finance Announcements distribution list.

**Existing configuration – Simulated evidence**

| Property                       | Value                     |
| ------------------------------ | ------------------------- |
| Group name                     | Finance Announcements     |
| Owner                          | Sarah Kelly               |
| Members                        | 15 Finance employees      |
| External senders               | Blocked                   |
| Allowed senders                | Sarah Kelly, Michael Ryan |
| Message approval               | Disabled                  |
| Exchange Online Service Health | Healthy                   |

### **5.2 Reported Incidents**

| User              | Reported issue                            | Investigation outcome               |
| ----------------- | ----------------------------------------- | ----------------------------------- |
| Emma Walsh        | Received an NDR when sending to the group | Not included in Allowed Senders     |
| Michael Ryan      | Successfully sent messages to the group   | Authorised sender                   |
| Patrick Brown     | Not receiving Finance announcements       | Missing group membership            |
| External supplier | Received an NDR when sending to the group | External sender restriction applied |

### **5.3 Non-Delivery Report Analysis**

An NDR provides information about an email that could not be delivered.

The exercise demonstrated that unsuccessful delivery does not necessarily indicate an Exchange Online service malfunction.

Email delivery can be prevented by intentionally configured administrative restrictions, including:

- External sender restrictions.
- Restricted internal senders.
- Missing sending authorisation.
- Other mail delivery policies.

The appropriate troubleshooting approach is to investigate the relevant configuration and available error information before making administrative changes.

## **6. Final Permission Verification**

A separate distribution list named **Purchasing Updates** was used to verify the distinction between receiving and sending permissions.

### **Existing Configuration**

| Employee | Department | Member | Allowed Sender |
| -------- | ---------- | ------ | -------------- |
| Emma     | Purchasing | Yes    | No             |
| Robert   | Purchasing | Yes    | Yes            |
| Michael  | Finance    | No     | Yes            |
| Sarah    | HR         | No     | No             |

- External senders: Blocked.
- Message approval: Disabled.

### **Expected Results**

| Verification                                 | Expected result                   |
| -------------------------------------------- | --------------------------------- |
| Michael sends an email to the group          | Allowed                           |
| Emma receives distributed emails             | Allowed                           |
| Emma sends an email to the group             | Not allowed                       |
| Robert sends an email to the group           | Allowed                           |
| Recipients of Robert's message               | Emma and Robert, as group members |
| Emma receives approved sending authorisation | Add Emma to Allowed Senders       |

The exercise confirmed that a user can be authorised to send messages to a distribution group without being a member.

Similarly, membership alone does not grant sending authorisation when explicit sender restrictions are configured.

## **7. Results and Verification**

All results represent simulated configurations, administrative decisions and expected behaviour.

| Administrative task                          | Result               |
| -------------------------------------------- | -------------------- |
| Communication solution selection             | Completed            |
| Distribution List configuration assessment   | Completed            |
| Group membership management                  | Correctly identified |
| Temporary Moderator assignment               | Correctly identified |
| External sender restrictions                 | Maintained           |
| Message approval troubleshooting             | Completed            |
| Allowed Senders investigation                | Completed            |
| NDR interpretation                           | Completed            |
| Sender and recipient permission verification | Completed            |
| Least privilege principles                   | Applied              |

## **8. Troubleshooting and Lessons Learned**

### **Distribution List vs Shared Mailbox**

A Distribution List distributes messages to its members, while a Shared Mailbox provides a common mailbox that authorised employees can manage.

A Microsoft 365 Group provides broader collaboration capabilities, including shared documents and calendars.

### **Membership vs Sending Authorisation**

An initial misunderstanding occurred regarding the relationship between group membership and sending permissions.

The subsequent exercises clarified that:

- Members receive distributed messages.
- Allowed Senders control who can send messages to restricted groups.
- Owners manage the group.
- Moderators approve messages when moderation is enabled.

These responsibilities do not automatically grant the permissions associated with one another.

### **Temporary Administrative Permissions**

An employee covering another employee's responsibilities should receive only the permissions required to perform the temporary duties.

Assigning a temporary Moderator is more appropriate than granting unnecessary group ownership.

### **Email Delivery Restrictions**

An NDR does not automatically indicate a technical failure. It may demonstrate that a configured security or communication restriction is functioning correctly.

### **Information Gathering**

Effective troubleshooting requires sufficient information about the affected user's membership, department, permissions and applicable administrative policies.

Decisions should be based on verified configuration rather than assumptions.

### **Least Privilege**

External sender access and additional administrative permissions should only be granted when supported by an approved business requirement.

## **9. Skills Developed**

- Exchange Online distribution group administration
- Distribution List and Shared Mailbox differentiation
- Microsoft 365 Group fundamentals
- Group membership management
- Delivery Management
- Allowed Senders configuration
- Message moderation
- Temporary permission management
- Internal and external sender restrictions
- NDR interpretation
- Email delivery troubleshooting
- Least privilege principles
- Level 1 IT Support decision-making

## **10. Conclusion**

This simulated laboratory demonstrated the administration and troubleshooting of Exchange Online distribution lists, focusing on group membership, sender restrictions, message approval and delegated responsibilities.

The exercise reinforced the importance of distinguishing between receiving permissions, sending authorisation and administrative responsibilities.

It also strengthened the ability to investigate email delivery issues, recognise intentionally configured restrictions and select appropriate administrative actions without granting unnecessary privileges.

**Lab status:** Completed – Simulated Exercise.


