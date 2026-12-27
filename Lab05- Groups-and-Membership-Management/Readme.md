
Lab 05 – Microsoft 365 Groups & Membership Management
Objective
Understand Microsoft 365 group types, create collaboration groups, manage owners and members, and modify group memberships following departmental changes.
Environment
- Simulated Microsoft 365 Admin Center
- Contoso Engineering Ltd. – fictional organisation
- Microsoft Teams and SharePoint Online
1. Group Type Assessment
Successfully identified the appropriate group types based on business requirements.
Business requirement	Group type
Departmental collaboration	Microsoft 365 Group
Financial document access	Security Group
Company announcements	Distribution Group
Resource access and email notifications	Mail-enabled Security Group
2. Microsoft 365 Group Creation
Navigated to:

Microsoft 365 Admin Center → Teams & groups → Active teams & groups → Add a Microsoft 365 group

Configured the following properties:
Property	Configuration
Group name	Purchasing-Collaboration
Email address	purchasing@contosoengineering.com
Group owner	David Collins
Members	David Collins, Emma Walsh, John Murphy
Privacy	Private
Microsoft Teams integration	Enabled
Successfully completed the simulated group creation process.
3. Group Membership Management
Scenario: John Murphy was transferred from the Purchasing Department to the Finance Department.

Reviewed existing memberships and identified the required changes.
Group	Administrative action
Purchasing-Collaboration	Remove membership
SG-Purchasing-Read	Remove membership
SG-ERP-Users	Retain membership
DL-AllEmployees	Retain membership
Finance-Team	Add membership
SG-Finance-Reports	Pending manager approval
The proposed membership changes preserve required ERP access while removing unnecessary Purchasing permissions.

Additional access to confidential financial reports requires confirmation of business necessity and manager approval.
Lessons Learned
- Microsoft 365 supports different group types for collaboration, security and email distribution.
- Group owners and members have different responsibilities.
- Private groups restrict collaboration to authorised members.
- Departmental transfers require a review of existing and requested permissions.
- Sensitive resource permissions should follow the Principle of Least Privilege.
Disclaimer
This laboratory was completed using a simulated Microsoft 365 administration environment. No live groups, memberships, Teams or SharePoint sites were modified.

