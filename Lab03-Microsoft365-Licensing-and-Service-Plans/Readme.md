
## **Lab 03 – Microsoft 365 Licensing & Service Plans**

### **Objective**

Understand Microsoft 365 business licensing, assign appropriate licences based on employee requirements and investigate service-level access issues.

### **Environment**

- Simulated Microsoft 365 Admin Center
- Contoso Engineering Ltd. – fictional organisation
- Microsoft 365 Business Basic, Standard and Premium

### **1. Licence Assessment and Assignment**

Reviewed employee requirements and assigned licences accordingly.

| Employee      | Department / Role     | Licence assigned  |
| ------------- | --------------------- | ----------------- |
| David Collins | Warehouse Assistant   | Business Basic    |
| Sarah Murphy  | Finance Administrator | Business Standard |
| Michael Ryan  | Project Engineer      | Business Premium  |

Licence selection was based on application requirements, device management and security requirements, avoiding unnecessary licensing costs.

### **2. Licence Availability Verification**

| Product           | Purchased | Assigned | Available |
| ----------------- | --------- | -------- | --------- |
| Business Basic    | 20        | 19       | 1         |
| Business Standard | 100       | 96       | 4         |
| Business Premium  | 25        | 25       | 0         |

All three simulated licence assignments were completed successfully.

### **3. Service Plan Troubleshooting**

**Incident:** Sarah Murphy could access Microsoft Excel, Teams and SharePoint but could not access her Outlook mailbox.

**Investigation:**

- Verified that Microsoft 365 Business Standard was assigned.
- Reviewed individual applications and services.
- Identified that Exchange Online (Plan 1) was disabled.

**Corrective action:**

- Enabled Exchange Online in the simulated licence configuration.
- Retained the existing Business Standard licence.
- Avoided an unnecessary licence upgrade.

**Verification:**

The simulated configuration confirmed that Exchange Online was enabled. In a live environment, mailbox functionality and user access would require further verification.

### **Lessons Learned**

- Microsoft 365 licences should be selected according to business requirements.
- Product licences and individual service plans are distinct.
- An assigned licence does not guarantee that all included services are enabled.
- Application access issues may result from disabled service plans.
- Licence upgrades should not be performed when the existing subscription meets the requirements.

### **Disclaimer**

This laboratory was completed using simulated Microsoft 365 administration data. No live accounts or licence configurations were modified.

