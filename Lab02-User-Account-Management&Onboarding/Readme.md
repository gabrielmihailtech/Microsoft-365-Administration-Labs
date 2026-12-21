Ai răspuns bine, cu o precizare privind permisiunile.

| Task                             | Rezultat | Observație                                                            |
| -------------------------------- | -------- | --------------------------------------------------------------------- |
| 1. Purchasing-Team               | ✅        | Grupul potrivit pentru Teams și SharePoint                            |
| 2. SG-Purchasing-Read            | 🟡       | Doar dacă oferă acces la documente suplimentare, necesare și aprobate |
| 3. Menținerea ticketului deschis | ✅        | Onboarding-ul nu este încă finalizat                                  |

Pentru punctul 2, trebuie să verifici ce acces oferă deja primul grup. Nu acordăm permisiuni suplimentare dacă nu sunt necesare – **Principle of Least Privilege**, același principiu pe care l-am studiat în Active Directory.

Observația ta privind atribuirea licenței înainte de începerea activității a fost foarte bună.

**Lab 02 este finalizat.** Ticketul simulat rămâne deschis, în așteptarea atribuirii licenței și a verificării accesului.

# **GitHub Report**

## **Lab 02 – User Account Management & Onboarding**

### **Scenario**

A new Purchasing Administrator, Emma Walsh, is joining Contoso Engineering Ltd. She requires access to Microsoft Outlook, Teams and SharePoint and will use a company-managed laptop.

### **Objective**

Perform a simulated employee onboarding process in a cloud-only Microsoft 365 environment while applying appropriate security and access management principles.

### **Environment**

- Simulated Microsoft 365 Admin Center
- Microsoft Entra ID
- Cloud-only infrastructure
- Fictional organisation and user data

### **Tasks Performed**

**1. User Account Creation**

Navigated to:

`Microsoft 365 Admin Center → Users → Active users → Add a user`

Configured the following account properties:

| Property                         | Configuration                      |
| -------------------------------- | ---------------------------------- |
| Display name                     | Emma Walsh                         |
| Username                         | emma.walsh\@contosoengineering.com |
| Department                       | Purchasing                         |
| Job title                        | Purchasing Administrator           |
| Usage location                   | Ireland                            |
| Administrative role              | Standard user                      |
| Automatic password generation    | Enabled                            |
| Password change at first sign-in | Required                           |

**2. Licence Management**

Created the simulated account without immediately assigning a licence because the employee had not yet started work.

Microsoft 365 Business Premium was identified as the appropriate bundled licence because of the organisation's Intune device management requirements.

Licence assignment remains pending until before the employee's first working session.

**3. Access Management**

Identified the Purchasing-Team group as the appropriate membership for departmental collaboration.

The SG-Purchasing-Read group was considered for additional document access, subject to verification of existing permissions and business requirements.

**4. Service Request Management**

The onboarding request remains open pending:

- Licence assignment
- Confirmation of appropriate group memberships
- Verification of application access
- Employee sign-in confirmation

### **Lessons Learned**

- Cloud-only user accounts can be created without on-premises Active Directory.
- User creation and licence assignment are separate administrative operations.
- Microsoft Intune provides centralised device and application management.
- Administrative privileges should not be assigned unnecessarily.
- Group membership should follow the Principle of Least Privilege.
- Onboarding requests should remain open until all required services and access have been verified.

### **Result**

Successfully completed the simulated account creation workflow and identified the remaining onboarding activities.

### **Disclaimer**

This laboratory was completed using a simulated Microsoft 365 administration environment. No live accounts, licences or group memberships were modified.

**GitHub folder:** `Lab-02-User-Account-Management-and-Onboarding`

**Microsoft 365 & Intune – Progress**

**2/25**

8% completed

Lab 01 – Tenant & Admin Center Fundamentals

Lab 02 – User Account Management & Onboarding

Lab 03 – Licensing & Service Plans

Data viitoare vom aprofunda licențele Microsoft 365, astfel încât să înțelegi diferențele dintre ele înainte să le alegi în alte scenarii.
