Lab 08 – Exchange Online & Mailbox Administration
1. Scenario
Contoso Engineering was expanding its operations and submitted several service requests requiring Exchange Online administration.

The requests involved different mailbox types, additional email addresses and the configuration of company resources that employees could reserve through Outlook Calendar.
2. Objectives
- Understand the different Exchange Online mailbox types.
- Identify the appropriate mailbox type for business requirements.
- Configure an additional email address for an existing mailbox.
- Understand the difference between a primary SMTP address and an email alias.
- Configure resource mailbox booking restrictions.
- Investigate common mailbox and reservation issues.
3. Environment and Tools
- Microsoft 365 Admin Center
- Exchange Admin Center
- Exchange Online
- Microsoft Outlook
- Outlook Calendar
Lab limitation: This exercise was conducted using simulated administrative interfaces and responses because tenant administrator access was unavailable. No changes were made to a live Exchange Online environment.
4. Tasks Performed
4.1 Mailbox Type Selection
Five service requests were reviewed to determine the appropriate Exchange Online solution.
Request ID	Business requirement	Selected solution
REQ-081	Individual employee email account	User Mailbox
REQ-082	Common supplier email address	Shared Mailbox
REQ-083	Meeting room reservations	Room Mailbox
REQ-084	Company vehicle reservations	Equipment Mailbox
REQ-085	Additional employee email address	Email Alias
The exercise demonstrated that different business requirements can be addressed through specialised mailbox types without creating unnecessary user accounts.
4.2 Email Alias Configuration
The Purchasing Manager requested an additional email address for Emma Walsh without creating a separate mailbox.

The following simulated navigation path was used:

Exchange Admin Center → Recipients → Mailboxes → Emma Walsh → Manage email address types

The additional SMTP address was configured as a secondary address.
Configuration	Value
Employee	Emma Walsh
Primary SMTP address	emma.walsh@contosoengineering.com
Secondary SMTP address	emma@contosoengineering.com
Separate mailbox required	No
Additional licence required	No
Primary address changed	No
Both email addresses were configured to deliver messages to the same mailbox.
4.3 Equipment Mailbox Configuration
Contoso Engineering purchased a company vehicle that employees needed to reserve through Outlook Calendar.

The appropriate mailbox type was identified as an Equipment Mailbox.

Simulated administrative location:

Exchange Admin Center → Recipients → Resources

The following configuration was established:
Property	Configuration
Resource name	Company Vehicle 01
Email address	vehicle01@contosoengineering.com
Mailbox type	Equipment Mailbox
Booking delegate	Robert Wilson
Maximum booking duration	480 minutes
Conflicting reservations	Not allowed
Approval required	Yes
Robert Wilson was designated as the responsible person for approving eligible booking requests.
4.4 Resource Booking Verification
Four independent booking requests were evaluated against the configured restrictions.
Employee	Requested duration	Existing conflict	Simulated result
Sarah	3 hours	No	Pending approval
Michael	10 hours	No	Rejected – Maximum duration exceeded
Emma	2 hours	Yes	Rejected – Booking conflict
John	8 hours	No	Pending approval
Sarah and John met the configured booking restrictions. Their reservations required approval from Robert Wilson.

Michael exceeded the maximum permitted booking duration, while Emma's requested reservation conflicted with an existing booking.
5. Troubleshooting
Three independent support incidents were investigated.
INC-081 – Email Alias Behaviour
An email sent to Emma's secondary email address was successfully delivered to her existing mailbox. However, Emma believed that the configuration was incorrect.

The available information did not establish a technical fault.

The appropriate support action was to obtain additional information from the user before making administrative changes.
INC-082 – Shared Mailbox Sending Permission
A Purchasing employee could read emails in a shared mailbox but could not send messages directly from its email address.

The investigation identified Send As as the relevant permission to verify.

Full Access alone does not grant sending permissions.
INC-083 – Pending Vehicle Reservation
An employee requested a four-hour vehicle reservation. The vehicle was available, but the reservation remained pending.

The likely explanation was that approval from the configured booking delegate was still required.
6. Results and Verification
All results represent simulated administrative evidence.
Administrative task	Result
Mailbox type identification	Successful
Email alias configuration	Successful
Original primary SMTP address preserved	Successful
Equipment Mailbox creation	Simulated successful
Booking delegate configuration	Successful
Maximum booking duration configuration	Successful
Conflicting booking identification	Successful
Reservation approval requirements	Correctly identified
Shared mailbox permission investigation	Completed
7. Lessons Learned
- Exchange Online provides different mailbox types for individual users, shared communications and resource reservations.
- An email alias allows an existing mailbox to receive messages through an additional address.
- Room and Equipment Mailboxes are administered as resources rather than ordinary shared mailboxes.
- Resource reservations can be controlled through booking restrictions and delegated approval.
- Mailbox reading and sending permissions are independent.
- Additional information should be requested when an incident description does not establish a technical problem.
- Licensing and administrative changes should not be made without sufficient evidence.
During the exercise, the Resources section and Equipment Mailbox type were initially confused with ordinary mailbox administration. The correct distinction was subsequently reviewed and understood.
8. Skills Developed
- Exchange Online administration fundamentals
- Exchange Admin Center navigation
- Mailbox type identification
- SMTP address and alias management
- Resource mailbox administration
- Booking delegate configuration
- Outlook Calendar reservation management
- Mailbox permission troubleshooting
- Level 1 IT Support investigation
9. Conclusion
This simulated laboratory introduced the fundamental administrative functions of Exchange Online, including mailbox selection, email alias configuration and resource reservation management.

The exercise strengthened the ability to select appropriate Exchange Online features according to business requirements and investigate common mailbox and calendar-related support incidents.

Lab status: Completed – Simulated Exercise.
