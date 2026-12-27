# **Lab 07 – Employee Offboarding and Microsoft 365 Data Retention**

## **1. Scenario**

Contoso Engineering received an employee offboarding request from the Purchasing Manager following the departure of David Collins, a Purchasing Administrator.

The company needed to prevent David from accessing corporate resources while preserving his business emails and documents. His manager, Robert Wilson, required continued access to relevant purchasing information to ensure business continuity.

| Request details            | Information                     |
| -------------------------- | ------------------------------- |
| Request ID                 | REQ-0071                        |
| Employee                   | David Collins                   |
| Department                 | Purchasing                      |
| Job title                  | Purchasing Administrator        |
| Manager                    | Robert Wilson                   |
| Assigned licence           | Microsoft 365 Business Standard |
| Mailbox size               | 8.4 GB                          |
| OneDrive storage used      | 3.2 GB                          |
| Company laptop             | Returned                        |
| Offboarding approval       | Approved                        |
| Data retention requirement | 90 days                         |

## **2. Objectives**

- Perform a structured Microsoft 365 employee offboarding process.
- Prevent unauthorised access following an employee's departure.
- Convert a User Mailbox into a Shared Mailbox.
- Configure mailbox delegation according to the principle of least privilege.
- Preserve business documents stored in OneDrive.
- Transfer relevant documents to SharePoint.
- Remove and recover an unused Microsoft 365 licence.
- Maintain business continuity while protecting company information.

## **3. Environment and Tools**

The following administrative services were represented in a simulated environment:

- Microsoft 365 Admin Center
- Microsoft Entra ID
- Exchange Online
- Microsoft OneDrive for Business
- SharePoint Online
- Microsoft 365 Business Standard

**Lab limitation:** This laboratory was conducted using simulated administrative interfaces, responses and evidence because tenant administrator access was unavailable. No changes were made to a live Microsoft 365 environment.

## **4. Tasks Performed**

### **4.1 Block Employee Access**

The employee's account was located using the following simulated navigation path:

`Microsoft 365 Admin Center → Users → Active users → David Collins`

Two administrative actions were selected:

- Block sign-in.
- Sign out of all sessions.

Blocking sign-in prevented new authentication attempts, while session revocation was initiated to invalidate existing authentication sessions.

The account was retained to preserve access to associated business data.

| Account property      | Simulated result     |
| --------------------- | -------------------- |
| Sign-in status        | Blocked              |
| Session revocation    | Requested            |
| Account deletion      | Not performed        |
| Microsoft 365 licence | Temporarily retained |

### **4.2 Convert User Mailbox to Shared Mailbox**

The employee's mailbox was accessed through the simulated administrative interface:

`Active users → David Collins → Mail → Convert to shared mailbox`

The conversion preserved existing emails and maintained the original email address while allowing authorised employees to access the mailbox through their own accounts.

| Mailbox property | Before           | After          |
| ---------------- | ---------------- | -------------- |
| Mailbox type     | User Mailbox     | Shared Mailbox |
| Storage used     | 8.4 GB           | 8.4 GB         |
| Existing emails  | Available        | Preserved      |
| Email address    | Existing address | Unchanged      |
| Online Archive   | Disabled         | Disabled       |
| Litigation Hold  | Disabled         | Disabled       |
| Direct sign-in   | Blocked          | Blocked        |

### **4.3 Configure Mailbox Delegation**

Robert Wilson required access to read and organise David's business emails. He did not require permission to send emails from David's address.

Three mailbox permission types were reviewed:

| Permission     | Purpose                                                 |
| -------------- | ------------------------------------------------------- |
| Full Access    | Open, read and manage mailbox contents                  |
| Send As        | Send emails appearing directly from the mailbox address |
| Send on Behalf | Send emails while identifying the delegated sender      |

Following the principle of least privilege, only the required permission was assigned.

| Permission     | Assigned to Robert Wilson |
| -------------- | ------------------------- |
| Full Access    | Yes                       |
| Send As        | No                        |
| Send on Behalf | No                        |

Additional permissions would require a justified business need and appropriate approval.

### **4.4 Manage OneDrive Business Documents**

David's OneDrive contained approximately 3.2 GB of data.

The simulated administrative action **Get access to files** was selected to obtain authorised access to the employee's documents.

Relevant purchasing records were identified for transfer to the Purchasing SharePoint document library.

The following approach was established:

1. Obtain authorised access to the employee's OneDrive.
2. Identify relevant business documents.
3. Transfer relevant records to the Purchasing SharePoint document library.
4. Verify the transferred documents.
5. Preserve the original data according to the company's 90-day retention requirement.

SharePoint was selected over another employee's individual OneDrive because departmental records should remain accessible independently of individual employee accounts.

### **4.5 Remove Microsoft 365 Licence**

Before removing the licence, the following conditions were verified within the simulated scenario:

- The mailbox had been converted to a Shared Mailbox.
- The mailbox size was 8.4 GB.
- No Online Archive or Litigation Hold was enabled.
- The simulated mailbox did not require a separate licence.
- Relevant OneDrive documents had been transferred and verified.
- Appropriate data retention arrangements had been confirmed.

David's Microsoft 365 Business Standard licence was then removed and made available for reassignment.

The associated user account was retained because the Shared Mailbox remained operational.

### **4.6 Data Retention and Account Lifecycle**

The company's requirement was to preserve the employee's business information for 90 days.

The user account was not scheduled for unconditional deletion upon expiration of this period.

Instead, a final review would be required to confirm:

- Whether the Shared Mailbox was still needed.
- Whether relevant business documents had been preserved.
- Whether additional retention obligations applied.
- Whether permanent deletion had been authorised.

## **5. Results and Verification**

All results below represent simulated administrative evidence.

| Administrative action                      | Result                    |
| ------------------------------------------ | ------------------------- |
| Block employee sign-in                     | Completed                 |
| Request session revocation                 | Completed                 |
| Convert User Mailbox to Shared Mailbox     | Completed                 |
| Preserve existing emails                   | Successful                |
| Assign Full Access to manager              | Completed                 |
| Restrict unnecessary mailbox permissions   | Successful                |
| Obtain authorised OneDrive access          | Completed                 |
| Transfer relevant documents to SharePoint  | Completed                 |
| Verify transferred documents               | Successful                |
| Confirm 90-day data retention arrangements | Completed                 |
| Remove Microsoft 365 licence               | Completed                 |
| Release licence for reassignment           | Successful                |
| Retain associated user account             | Completed                 |
| Permanent account deletion                 | Pending authorised review |

## **6. Troubleshooting and Lessons Learned**

### **Licence Removal Sequence**

The initial assessment considered immediately removing the employee's Microsoft 365 licence.

However, the exercise highlighted the importance of verifying that mailbox conversion, document preservation and applicable retention requirements have been addressed before removing the licence.

Removing a licence prematurely can affect access to associated Microsoft 365 services and data.

### **OneDrive vs SharePoint**

The exercise clarified the administrative differences between OneDrive and SharePoint.

| OneDrive for Business                               | SharePoint Online                                                  |
| --------------------------------------------------- | ------------------------------------------------------------------ |
| Individual employee workspace                       | Shared organisational workspace                                    |
| Associated with a user account                      | Associated with a site or department                               |
| Suitable for individual working documents           | Suitable for departmental records                                  |
| Requires lifecycle consideration during offboarding | Supports business continuity independently of individual employees |

### **Least Privilege**

The manager received only Full Access to the Shared Mailbox.

Send As and Send on Behalf permissions were not assigned because they were not required by the approved request.

### **Account Deletion**

Blocking an account is different from deleting it. An account may need to remain in place to support a Shared Mailbox or applicable data retention arrangements.

Permanent deletion should only occur after all business, security and retention requirements have been reviewed.

## **7. Skills Developed**

- Microsoft 365 employee lifecycle administration
- Employee offboarding procedures
- Account access management
- Session revocation
- Shared Mailbox conversion
- Exchange Online mailbox delegation
- OneDrive data preservation
- SharePoint document management
- Microsoft 365 licence recovery
- Least privilege principles
- Data retention fundamentals
- Business continuity and information protection

## **8. Conclusion**

This simulated laboratory demonstrated a structured Microsoft 365 employee offboarding process that balanced security, information preservation, licensing efficiency and business continuity.

The employee's access was blocked, business emails and documents were preserved, appropriate mailbox permissions were assigned, and the Microsoft 365 licence was released for future reassignment.

The exercise reinforced the importance of performing administrative operations in the correct sequence and avoiding unnecessary permissions or premature account deletion.

**Lab status:** Completed – Simulated Exercise.


