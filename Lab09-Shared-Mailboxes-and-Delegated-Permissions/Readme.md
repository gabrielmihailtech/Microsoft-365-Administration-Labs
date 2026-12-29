Lab 09 – Shared Mailboxes & Delegated Permissions
1. Scenario
Contoso Engineering wanted to centralise supplier communications within its Purchasing department by implementing a dedicated Shared Mailbox.

Several employees required different levels of access according to their responsibilities. The company also required visibility of messages sent by authorised employees from the shared email address.
Mailbox information	Value
Display name	Purchasing Support
Email address	purchasing.support@contosoengineering.com
Expected storage	15 GB
Online Archive	Not required
Advanced retention	Not required
Employee Exchange Online licences	Available
2. Objectives
- Create and configure a Shared Mailbox.
- Understand Shared Mailbox licensing requirements.
- Configure delegated mailbox permissions.
- Apply the principle of least privilege.
- Configure shared Sent Items behaviour.
- Differentiate between email forwarding and automatic replies.
- Investigate common Shared Mailbox access and sending issues.
3. Environment and Tools
- Microsoft 365 Admin Center
- Exchange Admin Center
- Exchange Online
- Microsoft Outlook
- Shared Mailbox delegation
- Microsoft 365 licensing
Lab limitation: This exercise was conducted using simulated administrative interfaces, configurations and verification results. No changes were made to a live Microsoft 365 tenant.
4. Tasks Performed
4.1 Business Requirements and Access Planning
Four employees were evaluated according to their business responsibilities.
Employee	Business requirement
Emma Walsh	Read, organise and send emails directly from Purchasing Support.
John Murphy	Read and organise existing emails only.
Robert Wilson	Read emails and send replies on behalf of Purchasing Support.
Sarah Kelly	No Purchasing-related responsibilities or approved access requirement.
The appropriate permissions were determined before configuring the mailbox.
4.2 Shared Mailbox Licensing Assessment
The expected mailbox storage was 15 GB, with no requirement for online archiving or advanced retention features.

All authorised employees already had valid Exchange Online licences.

Under the stated scenario conditions, an additional licence for the Shared Mailbox was not required.

The exercise reviewed the general 50 GB storage limit for an unlicensed Shared Mailbox and the potential need for additional licensing when advanced functionality or increased storage is required.
4.3 Shared Mailbox Creation
The following simulated administrative navigation path was selected:

Exchange Admin Center → Recipients → Mailboxes → Add shared mailbox

The mailbox was configured with the following information:
Property	Configuration
Display name	Purchasing Support
Email address	purchasing.support@contosoengineering.com
Mailbox type	Shared Mailbox
Direct sign-in	Blocked
Additional mailbox licence	Not required
Common password distributed	No
Authorised employees would access the Shared Mailbox using their individual Microsoft 365 accounts rather than shared credentials.
4.4 Delegated Mailbox Permissions
Three Exchange Online delegation permissions were reviewed.
Permission	Function
Full Access	Open, read and manage mailbox contents.
Send As	Send messages appearing directly from the shared mailbox address.
Send on Behalf	Send messages identifying the employee as acting on behalf of the shared mailbox.
The following permission configuration was established:
Employee	Full Access	Send As	Send on Behalf
Emma Walsh	Yes	Yes	No
John Murphy	Yes	No	No
Robert Wilson	Yes	No	Yes
Sarah Kelly	No	No	No
The permission assignments followed the principle of least privilege by providing only the access required for each employee's responsibilities.
4.5 Shared Sent Items Configuration
Emma sent a purchase order confirmation from the Purchasing Support mailbox.

John subsequently attempted to locate the confirmation in the shared Sent Items folder but could not find it.

The simulated investigation identified that copies of sent messages were not being saved in the Shared Mailbox.

The following settings were reviewed:
Setting	Initial status
Copy items sent as this mailbox	Disabled
Copy items sent on behalf of this mailbox	Disabled
Email forwarding	Disabled
Automatic replies	Disabled
The appropriate configuration was identified as:
Setting	Required configuration
Copy items sent as this mailbox	Enabled
Copy items sent on behalf of this mailbox	Enabled
Email forwarding	Unchanged
Automatic replies	Unchanged
This configuration allows authorised employees to review copies of messages sent through both delegation methods in the shared Sent Items folder.

John did not require additional sending permissions to read these messages.
4.6 Email Forwarding and Automatic Replies
Four mailbox configuration features were reviewed and matched against independent business requirements.
Business requirement	Appropriate setting
Deliver incoming emails to an additional manager's address	Email Forwarding
Notify customers automatically during a department closure	Automatic Replies
Preserve copies of messages sent on behalf of the mailbox	Copy items sent on behalf
Preserve copies of messages sent directly as the mailbox	Copy items sent as
The exercise clarified that these mailbox settings serve different purposes and do not grant sending permissions.

Email forwarding and automatic replies were reviewed as conceptual exercises rather than additional configuration changes to the Purchasing Support mailbox.
5. Troubleshooting
Four independent support cases were investigated.

Microsoft 365 Service Health and employee licensing were reported as functional within the simulated scenario.
Case 1 – Emma Walsh
Issue: Emma could read emails but received a permission error when attempting to send messages directly from Purchasing Support.

Appropriate action: Investigate the Send As permission and restore it if required and authorised.
Case 2 – John Murphy
Issue: John could no longer open the Shared Mailbox after his Full Access permission was accidentally removed.

Appropriate action: Restore the previously approved Full Access permission.
Case 3 – Robert Wilson
Issue: Robert could send messages on behalf of Purchasing Support, but the messages were not appearing in the shared Sent Items folder.

Appropriate action: Verify and enable the setting that saves copies of messages sent on behalf of the mailbox.

No additional delegation permission was required.
Case 4 – Sarah Kelly
Issue: Sarah requested access to Purchasing Support without an approved business justification.

Appropriate action: Request business justification and approval from the relevant manager or authorised mailbox owner before granting access.

No permissions were assigned without approval.
6. Results and Verification
All results represent simulated administrative evidence.
Verification	Result
Shared Mailbox creation	Successful
Additional mailbox licensing assessment	Completed
Individual account access	Configured
Full Access assignments	Successful
Send As assignment	Successful
Send on Behalf assignment	Successful
Shared Sent Items configuration	Successful
Unnecessary permissions avoided	Successful
Unauthorised access request	Pending approval
Troubleshooting scenarios	Completed
7. Lessons Learned
Independent Mailbox Permissions
Reading and sending permissions are separate administrative controls.

An employee with Full Access does not automatically receive Send As or Send on Behalf permissions.
Shared Mailbox Authentication
Shared Mailboxes should be accessed through authorised employee accounts rather than distributing common credentials.
Sent Items Behaviour
Messages sent from a Shared Mailbox may be stored in the individual sender's Sent Items folder by default.

Additional mailbox settings can preserve copies in the shared Sent Items folder to improve departmental visibility.
Configuration vs Permissions
An initial misunderstanding occurred regarding the relationship between email forwarding, automatic replies, sending permissions and Sent Items settings.

The subsequent exercises clarified that:
- Email forwarding redirects incoming messages.
- Automatic replies generate predefined responses.
- Send As and Send on Behalf control delegated sending rights.
- Sent Items settings control where copies of sent messages are stored.
Least Privilege
Mailbox permissions should be assigned according to approved business responsibilities rather than granting unrestricted access for possible future requirements.
8. Skills Developed
- Shared Mailbox creation and administration
- Exchange Online licensing fundamentals
- Mailbox delegation
- Full Access permission management
- Send As permission management
- Send on Behalf permission management
- Shared Sent Items configuration
- Email forwarding fundamentals
- Automatic replies configuration awareness
- Access request validation
- Mailbox troubleshooting
- Least privilege principles
9. Conclusion
This simulated laboratory demonstrated the administration of a departmental Shared Mailbox, including licensing assessment, delegated access, message visibility and troubleshooting.

The exercise reinforced the importance of distinguishing between mailbox permissions, message processing settings and licensing requirements.

It also strengthened administrative decision-making skills relevant to Service Desk, IT Support and Microsoft 365 Support roles.

Lab status: Completed – Simulated Exercise.
