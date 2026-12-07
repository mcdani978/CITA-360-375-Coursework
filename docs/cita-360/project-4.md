&nbsp;

# Project 4 - Modern OS Deployment with Windows Autopilot



??? note "1. Device Registration and Autopilot Setup"



       This section documents the registration of a Windows virtual machine with Windows Autopilot through Microsoft Intune. The goal was to register the device, configure an Autopilot deployment profile, and complete the Windows setup and enrollment process.



       **Autopilot Device Registration**



       PowerShell was used to install and run the Windows Autopilot information script. The device was registered with Intune so that it could be identified and managed through Windows Autopilot.



       ![Autopilot Device Registration](images/project-4/Screenshot1.png)



       **Autopilot Profile Configuration**



       A user-driven Autopilot deployment profile was configured in Intune. The profile included organizational branding, the option to skip user account setup, and Hybrid Azure AD Join.



       ![Autopilot Profile Configuration](images/project-4/Screenshot2.png)



       **Device Registration and Deployment**



       The registered virtual machine appeared under Windows Autopilot Devices in Intune. The device was then reset using Sysprep with the out-of-box experience (OOBE) option to begin the Autopilot provisioning process.



       ![Device in Windows Autopilot Devices](images/project-4/Screenshot3.png)



       ![Autopilot Setup Process](images/project-4/Screenshot4.png)



       ![Windows Out-of-Box Experience](images/project-4/Screenshot5.png)



       ![Autopilot Provisioning](images/project-4/Screenshot6.png)



       ![Device Enrollment Progress](images/project-4/Screenshot7.png)



       ![Completed Windows Setup](images/project-4/Screenshot8.png)



---



??? note "2. Application Deployment Through Microsoft Intune"



       Applications configured during Project 3 were used to test whether Intune could automatically deploy software to the Autopilot-enrolled virtual machine.



       The deployment included Microsoft 365 Apps, Microsoft Store applications, and a Win32 application. After the Autopilot setup process completed, the applications were downloaded and installed on the virtual machine.



       **Application Deployment Verification**



       ![Intune Application Deployment](images/project-4/Screenshot9.png)



       ![Installed Applications on the Virtual Machine](images/project-4/Screenshot10.png)



       The successful installation of the applications demonstrated that Intune could apply previously configured application assignments during the device provisioning process.



---



??? note "3. Compliance Policy Configuration"



       A device compliance policy was configured and assigned through Microsoft Intune. The policy included password requirements, a requirement for the Windows firewall to be enabled, and an additional compliance setting.



       **Compliance Policy Configuration**



       ![Compliance Policy Settings](images/project-4/Screenshot11.png)



       **Compliance Policy Assignment and Evaluation**



       The enrolled virtual machine was evaluated against the configured compliance requirements. Intune provided a compliance status that allowed the device's security configuration to be reviewed.



       ![Compliance Policy Status](images/project-4/Screenshot12.png)



       ![Device Compliance Results](images/project-4/Screenshot13.png)



---



??? note "4. Final Report, Troubleshooting, and Project Reflection"



       **Autopilot Workflow Summary**



       This project demonstrated how Windows Autopilot and Microsoft Intune can simplify the deployment of Windows devices. The process involved registering a virtual machine with Intune, configuring an Autopilot deployment profile, resetting the device, and completing the Windows out-of-box experience.



       After enrollment, Intune applied the application assignments configured in Project 3. A compliance policy was also configured to evaluate the device's security settings.



       **Challenges and Troubleshooting**



       At the beginning of the lab, I encountered several challenges with the first Windows client machine. I ran the required PowerShell commands, but they did not work as expected. I then attempted to upload the CSV file containing the Autopilot hardware hash to Intune. Although the upload was successful, I believe something may have been misconfigured during the process, which caused additional problems.



       After running Sysprep with the out-of-box experience option on the first client, the system became unresponsive and was no longer usable. I had to abandon that virtual machine and start over with a second client.



       The second client worked much better. I successfully connected it to Intune using the appropriate PowerShell commands. When I ran Sysprep with the out-of-box experience option again, the process worked as intended. The device proceeded through Windows setup, enrolled successfully, and began receiving its assigned applications.



       The application deployment process took approximately an hour and a half to finish, but all required applications eventually installed successfully.



       **Advantages of Modern Deployment Techniques**



       Windows Autopilot and Intune provide a modern approach to deploying and managing Windows devices. Instead of manually configuring each computer, administrators can register devices, apply deployment profiles, install applications, and enforce compliance policies through centralized cloud management.



       This approach is especially useful for organizations that need to prepare devices for employees working remotely or across multiple locations. It reduces manual setup work and helps ensure that devices receive consistent configurations and required software.



       **Project Outcome**



       I successfully completed the Autopilot deployment process using a second virtual machine after troubleshooting issues with the first one. The device enrolled through Intune, completed the Windows setup experience, and received its assigned applications. I also configured and tested a compliance policy.



       This project gave me hands-on experience with Windows Autopilot, Intune device registration, automated operating system deployment, application provisioning, compliance policies, and troubleshooting deployment issues.



