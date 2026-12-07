
# Project 1 - On-Premises Active Directory, Entra ID Synchronization, and MFA

??? note "1. On-Premises Network Setup"

    This section documents the setup of an on-premises Windows network using a domain controller, Active Directory, DNS, and DHCP. A Windows client was joined to the domain, and Active Directory objects, organizational units, and network shares were configured.

    **Domain Controller and Domain Setup**

    ![Domain Controller Setup](images/project-1/Screenshot1.png)

    ![Active Directory Configuration](images/project-1/Screenshot2.png)

    ![DNS and DHCP Configuration](images/project-1/Screenshot3.png)

    ![Windows Client Domain Join](images/project-1/Screenshot4.png)

    **User Account and Security Group Creation**

    ![User Account Creation](images/project-1/Screenshot5.png)

    ![Security Group Creation](images/project-1/Screenshot6.png)

    **Organizational Unit Creation**

    Created the `member_servers` and `windows_clients` organizational units to organize domain computers.

    ![Organizational Units](images/project-1/Screenshot7.png)

    **Software Deployment Group**

    Created a security group named `software_deploy`.

    ![Software Deployment Group](images/project-1/Screenshot8.png)

    **Network Share and Access Restrictions**

    Created a network share and configured permissions to restrict access.

    ![Network Share Configuration](images/project-1/Screenshot9.png)

    ![Share Permissions](images/project-1/Screenshot10.png)

    ![Share Access Validation](images/project-1/Screenshot11.png)

    **Hidden Network Share**

    ![Hidden Network Share](images/project-1/Screenshot12.png)

    **Administrative Shares**

    ![Administrative Shares](images/project-1/Screenshot13.png)

---

??? note "2. Microsoft Entra Connect Configuration and Synchronization"

    Configured Microsoft Entra Connect to synchronize the on-premises Active Directory environment with Microsoft Entra ID. Synchronization settings included filtering options and password synchronization.

    **Entra Connect Setup**

    ![Entra Connect Setup](images/project-1/Screenshot14.png)

    **Synchronization Settings**

    ![Synchronization Configuration](images/project-1/Screenshot15.png)

    ![Synchronization Filtering](images/project-1/Screenshot16.png)

    ![Password Synchronization Settings](images/project-1/Screenshot17.png)

    **Manual Synchronization and Schedule**

    A manual synchronization can be initiated through PowerShell using a Full Sync, Delta Sync, or Initial Sync. I performed a Full Sync, as shown in the screenshot.

    By default, automatic synchronization runs every 30 minutes. The next scheduled synchronization is a Delta Sync, which only processes changes since the previous synchronization. Synchronization logs are retained for seven days before being purged.

    ![Manual Synchronization and Schedule](images/project-1/Screenshot18.png)

---

??? note "3. User Provisioning and Management"

    This section demonstrates how Active Directory users and groups synchronize to Microsoft Entra ID and how changes made on-premises are reflected in Microsoft 365.

    **User and Group Synchronization**

    ![Synchronized User Account](images/project-1/Screenshot19.png)

    ![Synchronized Security Group](images/project-1/Screenshot20.png)

    **User Attribute Synchronization**

    Demonstrated how changes to user attributes, such as a user's name or job title, in on-premises Active Directory synchronize to Microsoft 365.

    ![On-Premises User Attribute Changes](images/project-1/Screenshot21.png)

    ![Synchronized Microsoft 365 User Attributes](images/project-1/Screenshot22.png)

    **Disabling a User Account**

    Disabled a user account in on-premises Active Directory and observed the resulting change in Microsoft 365.

    ![Disabled Active Directory User](images/project-1/Screenshot23.png)

    ![Microsoft 365 Account Status](images/project-1/Screenshot24.png)

---

??? note "4. Multifactor Authentication (MFA) Implementation"

    Implemented Multifactor Authentication for Microsoft 365 user accounts to strengthen account security. MFA was configured for a group of users, requiring them to complete setup during their next login.

    **MFA Group Configuration**

    ![MFA Group Settings](images/project-1/Screenshot25.png)

    **Sample User MFA Setup**

    Enabled MFA for a sample user account and then attempted to sign in to Microsoft 365. The user was prompted to configure MFA using a phone and an authentication app.

    ![MFA Setup Step 1](images/project-1/Screenshot26.png)

    ![MFA Setup Step 2](images/project-1/Screenshot27.png)

    ![MFA Setup Step 3](images/project-1/Screenshot28.png)

    ![MFA Setup Step 4](images/project-1/Screenshot29.png)

    ![MFA Setup Step 5](images/project-1/Screenshot30.png)

    ![MFA Setup Step 6](images/project-1/Screenshot31.png)

    ![MFA Setup Step 7](images/project-1/Screenshot32.png)

    ![MFA Setup Step 8](images/project-1/Screenshot33.png)

    ![MFA Setup Step 9](images/project-1/Screenshot34.png)

    ![MFA Setup Step 10](images/project-1/Screenshot35.png)

    ![MFA Setup Step 11](images/project-1/Screenshot36.png)

    ![MFA Setup Step 12](images/project-1/Screenshot37.png)

    ![MFA Setup Step 13](images/project-1/Screenshot38.png)

    ![MFA Setup Step 14](images/project-1/Screenshot39.png)

    **Benefits of Multifactor Authentication**

    MFA strengthens authentication by requiring an additional verification step, such as a code or approval through a phone. This makes accounts more secure because a stolen password alone is not enough to access the account.

---

??? note "5. PowerShell Integration"

    Used PowerShell to initiate a manual full synchronization between on-premises Active Directory and Microsoft Entra ID.

    The command forces a full synchronization, which is useful when synchronization is not working properly or when recent changes need to be processed immediately instead of waiting for the automatic 30-minute cycle.

    ![PowerShell Full Synchronization Command](images/project-1/Screenshot40.png)

    **PowerShell for Active Directory Management**

    PowerShell is a powerful tool for managing Active Directory because it allows administrators to create, update, and delete users, groups, and other directory objects using commands. It also saves time by automating tasks that would otherwise take much longer to complete manually.

---

??? note "6. In-Class PowerShell Activity"

    Completed an in-class activity on the domain controller using PowerShell. The activity demonstrated how to create and manage organizational units, groups, and users.

    **Create an Organizational Unit with a Description**

    ![Create Organizational Unit](images/project-1/Screenshot41.png)

    **Create a Group Within the Organizational Unit**

    ![Create Group Within OU](images/project-1/Screenshot42.png)

    **Create Users Within the Group**

    ![Create Users Within Group](images/project-1/Screenshot43.png)

    **Modify the Organizational Unit Description**

    ![Modify OU Description](images/project-1/Screenshot44.png)

    **Remove a User from the Group**

    ![Remove User from Group](images/project-1/Screenshot45.png)