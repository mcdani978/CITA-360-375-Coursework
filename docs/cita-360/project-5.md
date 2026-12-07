&nbsp;

# Project 5 - Advanced OS Deployment and Customization


??? note "1. Deployment Profile and Autopilot Setup"



    This section documents the creation of a new Windows Autopilot deployment profile and the registration of a Windows virtual machine through Microsoft Intune.



    **New Autopilot Deployment Profile**



    A new deployment profile was created for this lab to explore more advanced device deployment options. I continued using the user-driven Autopilot approach because of the limitations of my virtual machine environment.



    ![New Autopilot Deployment Profile](images/project-5/Screenshot1.png)



---



??? note "2. Advanced Application Deployment"



    **Device Registration**



    I used PowerShell commands to export a CSV file containing the device's unique hardware information. Since the virtual machines were clones, generating a unique CSV file allowed me to register the device separately. I emailed the CSV file to my physical computer so I could upload it to Intune.



    ![Autopilot Hardware Information Export](images/project-5/Screenshot2.png)



    The device was successfully registered in Microsoft Intune.



    ![Device Registration in Intune](images/project-5/Screenshot3.png)



    ![Registered Device Details](images/project-5/Screenshot4.png)



    **Windows Out-of-Box Experience**



    Restarting the virtual machine did not automatically trigger the out-of-box experience. I had to locate the required file manually through File Explorer to begin the process.



    ![Starting the Out-of-Box Experience](images/project-5/Screenshot5.png)



    ![Windows Setup Process](images/project-5/Screenshot6.png)



    ![Autopilot Provisioning](images/project-5/Screenshot7.png)



    ![Device Configuration](images/project-5/Screenshot8.png)



    ![Completing Device Setup](images/project-5/Screenshot9.png)



    **Application Deployment Verification**



    Applications assigned to all devices in previous projects were automatically deployed to the new client machine, identified as Cita360Win10num6. This demonstrated how Intune can reuse existing application assignments when enrolling additional devices.



    ![Previously Configured Application Assignments](images/project-5/Screenshot10.png)



    ![Application Deployment](images/project-5/Screenshot11.png)



    ![Microsoft Store Applications](images/project-5/Screenshot12.png)



    ![Additional Application Deployment](images/project-5/Screenshot13.png)



    ![Installed Applications on the Client](images/project-5/Screenshot14.png)



---



??? note "3. Automating OneDrive and SharePoint"



    **Known Folder Move (KFM)**



    I enabled Known Folder Move in OneDrive to synchronize the Desktop, Documents, and Pictures folders. This allows important user files to be backed up and synchronized through OneDrive rather than remaining only on the local device.



    ![OneDrive Folder Synchronization](images/project-5/Screenshot15.png)



    ![Synced OneDrive Folders](images/project-5/Screenshot16.png)



    **SharePoint Integration**



    I also configured a SharePoint library using the Add to OneDrive option. This allowed the library to appear alongside the user's OneDrive content and synchronize through the OneDrive client.



    ![SharePoint Library Integration](images/project-5/Screenshot17.png)



    ![SharePoint Synchronization](images/project-5/Screenshot18.png)



    Initially, folder synchronization did not work as expected. I resolved this by manually enabling folder backup through the OneDrive system tray icon. Once enabled, the folders began synchronizing properly within the OneDrive directory.



---



??? note "4. Advanced Compliance Policies"



    **Compliance Policy Configuration**



    I created an advanced compliance policy for Windows 10 and Windows 11 devices. The policy included BitLocker encryption requirements, strong passwords with a minimum length of eight characters, and a low machine risk score.



    Noncompliant devices were configured to be marked immediately, users were notified through email, and devices were scheduled to be added to the retire list after one day.



    ![Advanced Compliance Policy](images/project-5/Screenshot19.png)



    ![Compliance Policy Settings](images/project-5/Screenshot20.png)



    ![Compliance Policy Enforcement](images/project-5/Screenshot21.png)



    **Testing Device Noncompliance**



    To test the policy, I disabled Real-Time Protection in Windows Virus and Threat Protection settings on the Cita360Win10num6 client. This caused the device to appear as noncompliant in Intune.



    The policy was expected to send an email notification and retire the device if it remained noncompliant for one day.



    ![Disabling Real-Time Protection](images/project-5/Screenshot22.png)



    ![Device Marked as Noncompliant](images/project-5/Screenshot23.png)



    **Email Notification**



    An email notification was received showing that the device had failed its compliance requirements.



    ![Noncompliance Email Notification](images/project-5/Screenshot24.png)



---



??? note "5. Final Report, Troubleshooting, and Project Reflection"



    **Autopilot Approach**



    For this lab, I used the user-driven Autopilot deployment method. This required me to sign in with the account created for this class during the initial Windows setup. After signing in, the rest of the process was largely automated. The device joined Microsoft Entra ID, enrolled in Intune, configured itself, and began installing assigned applications.



    I chose user-driven deployment because of the limitations of my virtual machine environment. This allowed me to explore advanced deployment and management features without relying on Self-Deploying Mode.



    **Advanced Application Deployment**



    I reused applications configured through Intune in previous labs. These applications were already assigned to deploy across all devices, allowing the new client machine to receive them automatically. The deployed applications included Company Portal, ChatGPT, PDFGear, and Minecraft Education Edition, along with other previously configured applications.



    **OneDrive and SharePoint Integration**



    I enabled Known Folder Move to back up the Desktop, Documents, and Pictures folders to OneDrive. I also mapped a SharePoint library using the Add to OneDrive option.



    Initially, folder synchronization did not work as expected. I resolved this by manually enabling folder backup through the OneDrive system tray icon. After enabling the setting, the folders began synchronizing properly within the OneDrive directory.



    **Compliance Policy and Testing**



    I created a compliance policy that checked antivirus protection, password requirements, BitLocker encryption, and overall device health.



    To test noncompliance, I disabled Real-Time Protection on the Windows client. This caused Intune to mark the device as noncompliant and triggered an email notification. According to the configured policy, a device remaining noncompliant for more than 24 hours would be retired.



    **Challenges and Solutions**



    I encountered several challenges throughout the project:



    - **Device registration:** Because the virtual machines were clones, I used a PowerShell script to generate unique hardware information in a CSV file. I transferred the file to my physical computer so I could upload it to Intune.

    - **Out-of-Box Experience:** Restarting the device did not trigger OOBE automatically. I located and launched the required file manually through File Explorer.

    - **Delayed application and policy synchronization:** Some changes did not appear immediately. I learned to manually synchronize the device through the Intune client to help apply updates.

    - **OneDrive synchronization:** I initially had difficulty locating the correct settings for folder backup. Enabling folder backup through the OneDrive system tray resolved the issue.

    - **Testing noncompliance:** I had difficulty simulating a noncompliant device. Disabling Real-Time Protection successfully triggered the expected compliance status change.



    **Project Reflection**



    This lab gave me hands-on experience deploying and managing Windows devices using Microsoft Intune and Microsoft Endpoint Manager. It was valuable to see how Autopilot, application deployment, OneDrive, SharePoint, and compliance policies work together in a managed environment.



    I learned how existing application assignments can simplify the setup of additional devices, how OneDrive can protect and synchronize important user folders, and how compliance policies can identify devices that do not meet organizational security requirements.



    These techniques are useful in real-world IT environments because they reduce manual setup, provide a consistent user experience, protect organizational data, and help administrators maintain security across managed devices.



