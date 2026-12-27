
## **Lab 04 – Microsoft 365 Admin Roles & Permissions**

### **Objective**

Understand Microsoft 365 administrative roles, assign permissions according to employee responsibilities and investigate insufficient permission errors.

### **Environment**

- Simulated Microsoft 365 Admin Center
- Contoso Engineering Ltd. – fictional organisation
- Role-Based Access Control (RBAC)

### **1. Administrative Role Assessment**

Reviewed employee responsibilities and selected appropriate administrative roles.

| Employee     | Assigned role          |
| ------------ | ---------------------- |
| John Smith   | Helpdesk Administrator |
| David Brown  | User Administrator     |
| Sarah Kelly  | Exchange Administrator |
| Patrick Ryan | Global Reader          |

Applied the Principle of Least Privilege to avoid unnecessary administrative permissions.

### **2. Role Assignment**

Navigated through the simulated administrative portal:

`Microsoft 365 Admin Center → Roles → Role assignments`

Selected the relevant administrative roles and assigned them to the designated users.

All four simulated role assignments were completed successfully.

### **3. Insufficient Permissions Investigation**

**Incident:** John Smith received an access denied error when attempting to create a new employee account.

**Investigation:**

- Account status: Enabled
- Authentication: Successful
- Service Health: Healthy
- Assigned role: Helpdesk Administrator

**Root cause:** Insufficient administrative permissions.

**Recommended resolution:**

- Escalate the service request to David Brown, who holds the User Administrator role.
- Avoid granting unnecessary additional privileges to John Smith.
- Confirm successful account creation before closing the request.

### **Lessons Learned**

- Authentication and authorisation are different processes.
- Administrative roles determine which operations a user can perform.
- Helpdesk Administrators and User Administrators have different responsibilities.
- Global Administrator privileges should not be assigned unnecessarily.
- Functional escalation is appropriate when a task exceeds the permissions of a support technician.

### **Disclaimer**

This laboratory was completed using a simulated Microsoft 365 administration environment. No live administrative roles or permissions were modified.


Lab 05 – Groups & Membership Management
