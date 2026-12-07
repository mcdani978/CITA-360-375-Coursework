&nbsp;
# Project 2 - Group Policy and Intune Client Control

??? note "1. Group Policy Objects (GPO) Setup"

    This section documents the creation and configuration of Group Policy Objects linked to the Windows client or member server organizational units. The policies were used to secure and customize the Windows environment.

    **Group Policy Configuration and Loopback Processing**

    ![GPO Configuration](images/project-2/Screenshot1.png)

    ![Group Policy Settings](images/project-2/Screenshot2.png)

    **Scheduled Windows Updates**

    Configured Windows updates to occur weekly.

    ![Update Schedule](images/project-2/Screenshot3.png)

    ![Update Configuration](images/project-2/Screenshot4.png)

    ![Update Policy Settings](images/project-2/Screenshot5.png)

    **Disable Guest Accounts**

    ![Guest Account Policy](images/project-2/Screenshot6.png)

    **Enable Dark Mode**

    ![Dark Mode Configuration](images/project-2/Screenshot7.png)

    ![Dark Mode Policy](images/project-2/Screenshot8.png)

    ![Dark Mode Result](images/project-2/Screenshot9.png)

    **Custom Domain Welcome Screen**

    ![Welcome Screen Configuration](images/project-2/Screenshot10.png)

    ![Welcome Screen Policy](images/project-2/Screenshot11.png)

    ![Welcome Screen Result](images/project-2/Screenshot12.png)

    **Remove Server Shutdown Event Tracker**

    ![Shutdown Event Tracker Policy](images/project-2/Screenshot13.png)

    ![Shutdown Event Tracker Result](images/project-2/Screenshot14.png)

    **Windows Antivirus Policy**

    Configured the assigned policy to disable Windows Antivirus.

    ![Antivirus Policy](images/project-2/Screenshot15.png)

    ![Antivirus Configuration](images/project-2/Screenshot16.png)

    **Disable Cortana**

    ![Cortana Policy](images/project-2/Screenshot17.png)

    **Disable USB Port Access**

    ![USB Access Policy](images/project-2/Screenshot18.png)

    ![USB Policy Configuration](images/project-2/Screenshot19.png)

    **Deploy Chrome and 7-Zip Through Group Policy**

    ![Software Deployment Configuration](images/project-2/Screenshot20.png)

    ![Chrome Deployment](images/project-2/Screenshot21.png)

    ![7-Zip Deployment](images/project-2/Screenshot22.png)

    ![Software Deployment Result](images/project-2/Screenshot23.png)

---

??? note "2. Microsoft Intune Enrollment and Policy Configuration"

    This section documents enrolling a Windows client into Microsoft Intune and configuring cloud-based policies to manage and monitor the enrolled device.

    **Device Enrollment**

    ![Intune Device Enrollment](images/project-2/Screenshot24.png)

    **Compliance Policy**

    Created a compliance policy that displays a warning message when a device does not meet the required compliance conditions.

    ![Compliance Policy Configuration](images/project-2/Screenshot25.png)

    ![Compliance Policy Result](images/project-2/Screenshot26.png)

    **Camera Restriction Policy**

    Configured an Intune policy to disable camera access for client devices.

    ![Camera Policy Configuration](images/project-2/Screenshot27.png)

    ![Camera Policy Result](images/project-2/Screenshot28.png)

    **Device Monitoring and Inventory**

    Configured monitoring to collect battery cycle count, instance name, and operating system build version every 24 hours.

    ![Device Monitoring Configuration](images/project-2/Screenshot29.png)

    ![Device Monitoring Result](images/project-2/Screenshot30.png)

---

??? note "3. Reporting, Troubleshooting, and Comparison"

    **Troubleshooting Group Policy**

    Initially, several Group Policy settings were not applying correctly. After troubleshooting, I discovered that the Windows 10 client computers had incorrect time settings and were not configured for Eastern Time. I corrected the time settings on the computers, which allowed the policies to apply successfully.

    I also learned to use `gpupdate /force` to refresh Group Policy settings and `gpresult` to verify which policies were being applied. These commands helped me confirm that the configurations were working as expected.

    **Intune Enrollment and Policy Deployment**

    Enrolling a device in Microsoft Intune involved registering the device through the Intune portal. After enrollment, I created policies and assigned them to the appropriate groups. I then verified that the policies were applied to the enrolled device.

    **Group Policy vs. Microsoft Intune**

    Group Policy and Intune both provide tools for managing devices, but they use different approaches. Group Policy applies settings through on-premises Active Directory and is useful for managing computers connected to a domain. Intune uses cloud-based management, making it more flexible for remote devices and organizations with users working from different locations.

    **Project Outcome**

    I successfully configured and applied policies through both Group Policy and Microsoft Intune. This project provided practical experience with traditional domain-based management, cloud-based device management, policy troubleshooting, and device compliance.




