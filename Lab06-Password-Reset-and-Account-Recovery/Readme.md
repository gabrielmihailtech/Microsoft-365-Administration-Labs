# **Lab 06 – Password Change and Desktop Application Troubleshooting**

## **1. Scenario**

Contoso Engineering received a support ticket from Emily Wilson, a Finance Administrator who was unable to sign in to Outlook Desktop and Microsoft Teams Desktop after changing her password the previous day.

The user was working on a company laptop and had a valid Microsoft 365 Business Standard licence.

| Incident details      | Information                    |
| --------------------- | ------------------------------ |
| Ticket ID             | INC-0061                       |
| User                  | Emily Wilson                   |
| Department            | Finance                        |
| Priority              | P3                             |
| Affected applications | Outlook and Microsoft Teams    |
| Device                | Company laptop                 |
| Assigned role         | Helpdesk Administrator         |
| Environment           | Simulated Microsoft 365 tenant |

## **2. Objectives**

- Investigate authentication issues affecting Microsoft 365 desktop applications.
- Verify user licensing and application activation.
- Differentiate between browser and desktop authentication problems.
- Understand the impact of cached authentication credentials.
- Restore application access without unnecessary password resets or permission changes.
- Verify application functionality before closing the incident.

## **3. Environment and Tools**

The following services and administrative interfaces were represented in a simulated environment:

- Microsoft 365 Admin Center
- Microsoft Entra ID
- Microsoft 365 Service Health
- Microsoft Outlook Desktop and Web
- Microsoft Teams Desktop and Web
- Microsoft 365 Business Standard

**Lab limitation:** The exercise was conducted using simulated administrative responses and evidence because tenant administrator access was unavailable. No changes were made to a live Microsoft 365 environment.

## **4. Investigation**

### **4.1 User Account Verification**

The initial investigation focused on verifying the user's identity, account permissions, licence assignment and authentication history.

| Security check               | Simulated result                |
| ---------------------------- | ------------------------------- |
| User identity                | Verified                        |
| Account role                 | Standard user                   |
| Assigned licence             | Microsoft 365 Business Standard |
| Last successful sign-in      | Previous day, 16:42             |
| Password changed             | Previous day, 17:05             |
| Latest failed sign-in        | Current day, 08:15              |
| Device                       | Registered company laptop       |
| Sign-in location             | Ireland                         |
| Suspicious activity          | None detected                   |
| Microsoft 365 Service Health | Healthy                         |

The identity-related information was provided by the authorised administration team within the simulated scenario.

### **4.2 Application Access Investigation**

The investigation established that Emily could successfully authenticate using her new password through the browser versions of Outlook and Teams.

However, both desktop applications continued to experience authentication failures.

| Component                      | Simulated result      |
| ------------------------------ | --------------------- |
| Device authorised              | Yes                   |
| Device compliant               | Yes                   |
| Desktop applications activated | Yes                   |
| Outlook Web                    | Working               |
| Teams Web                      | Working               |
| Outlook Desktop                | Authentication failed |
| Teams Desktop                  | Authentication failed |

The assigned Microsoft 365 Business Standard licence already included the required desktop applications.

Therefore, additional licensing or permissions were not necessary.

## **5. Root Cause Analysis**

The likely cause was outdated cached authentication information or an existing authentication session within the desktop applications following the user's password change.

The following observations supported this conclusion:

- Both desktop applications worked before the password change.
- The new password worked successfully in the browser.
- The device was authorised and compliant.
- The Microsoft 365 licence was appropriate.
- No service outages or suspicious sign-in activity were identified.

Although the exact underlying token or credential issue was not independently verified, the simulated resolution supported this diagnosis.

## **6. Resolution**

The following corrective actions were applied within the simulated scenario:

1. Sign out of Outlook Desktop and Microsoft Teams Desktop.
2. Close both applications.
3. Reopen the applications.
4. Sign in using the newly established password.
5. Verify authentication and application functionality.

No password reset, licence modification or additional permission assignment was required.

## **7. Results and Verification**

| Verification test               | Simulated result |
| ------------------------------- | ---------------- |
| Outlook Desktop authentication  | Passed           |
| Sending emails                  | Passed           |
| Receiving emails                | Passed           |
| Teams Desktop authentication    | Passed           |
| Teams messaging                 | Passed           |
| Teams calls                     | Passed           |
| Password reset required         | No               |
| Licence modification required   | No               |
| Additional permissions required | No               |
| Incident status                 | Resolved         |

All required application functions were successfully verified within the simulated environment.

## **8. Troubleshooting and Lessons Learned**

During the investigation, insufficient desktop application permissions and licensing restrictions were initially considered possible causes.

However, the available evidence confirmed that the user already had the appropriate licence, device authorisation and application activation.

The key lessons learned were:

- Successful browser authentication can help isolate desktop application issues.
- Cached authentication information may cause problems following a password change.
- Authentication failures do not necessarily indicate insufficient permissions or licensing.
- Password resets and permission changes should only be performed when justified by evidence.
- Application functionality must be verified before closing a support incident.
- Troubleshooting should prioritise identifying the cause rather than making unnecessary administrative changes.

## **9. Skills Developed**

- Microsoft 365 application troubleshooting
- Licence and service verification
- Authentication issue investigation
- Cached credential awareness
- Root cause analysis
- Least privilege principles
- Incident resolution and verification
- Level 1 IT Support procedures

## **10. Conclusion**

This simulated laboratory demonstrated a realistic Microsoft 365 support incident involving desktop application authentication following a password change.

The issue was resolved through application reauthentication without unnecessary password resets, licence changes or additional permissions.

The exercise strengthened troubleshooting and decision-making skills relevant to Service Desk, IT Support and Microsoft 365 Support roles.

**Lab status:** Completed – Simulated Exercise.


