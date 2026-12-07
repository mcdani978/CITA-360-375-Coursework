&nbsp;

# Project 3 - Software Deployment Solution



??? note "1. Group Policy Software Deployment"

    This section documents the use of Group Policy to deploy software packages to Windows client systems. A Group Policy Object (GPO) was created and linked to the appropriate organizational unit to distribute Google Chrome and 7-Zip to the Windows clients.

    **GPO Software Deployment Configuration**

    ![GPO Configuration](images/project-3/Screenshot1.png)

    ![Software Package Configuration](images/project-3/Screenshot2.png)

    ![Software Deployment Settings](images/project-3/Screenshot3.png)

    **Software Installation Verification**

    The deployment was verified on a client system to confirm that the software was installed successfully.

    ![Client Software Verification](images/project-3/Screenshot4.png)

---

??? note "2. Microsoft Intune App Deployment"

    This section documents the deployment of Microsoft 365 Apps, Microsoft Store applications, and a Win32 application through Microsoft Intune.

    **Microsoft 365 Apps for Windows 10 and Later**

    Microsoft 365 applications were configured for deployment through Intune. The deployed applications included Outlook, PowerPoint, Publisher, Microsoft Teams, and Word.

    ![Microsoft 365 Deployment](images/project-3/Screenshot5.png)

    ![Microsoft 365 App Configuration](images/project-3/Screenshot6.png)

    ![Microsoft 365 Deployment Settings](images/project-3/Screenshot7.png)

    ![Microsoft 365 App Assignment](images/project-3/Screenshot8.png)

    ![Microsoft 365 Deployment Details](images/project-3/Screenshot9.png)

    ![Microsoft 365 App Verification](images/project-3/Screenshot10.png)

    **Microsoft Store App Deployment**

    Five Microsoft Store applications were deployed through Intune: ChatGPT, Minecraft Education, PDFGear, Company Portal, and Microsoft Loop.

    ![Microsoft Store App Deployment](images/project-3/Screenshot11.png)

    ![Store App Configuration](images/project-3/Screenshot12.png)

    ![Store App Assignment](images/project-3/Screenshot13.png)

    ![Store App Deployment Details](images/project-3/Screenshot14.png)

    ![Store App Configuration Details](images/project-3/Screenshot15.png)

    ![Store App Verification](images/project-3/Screenshot16.png)

    **Win32 Application Deployment**

    Notepad++ was deployed as a Win32 application through Microsoft Intune.

    ![Notepad++ Deployment Configuration](images/project-3/Screenshot17.png)

    ![Notepad++ Deployment Verification](images/project-3/Screenshot18.png)

---

??? note "3. Comparison of Deployment Methods"

    Group Policy and Microsoft Intune are both useful tools for deploying software and managing devices, but they serve different environments.

    **Group Policy**

    Group Policy is best suited for computers connected to an organization's local network and managed through Active Directory. It can deploy software and apply configurations quickly to domain-joined Windows computers.

    Its main strengths are centralized management, fast policy application, and integration with an existing Windows domain environment. Its limitations include being primarily designed for Windows devices and relying on domain connectivity or access to the organization's network.

    **Microsoft Intune**

    Intune provides cloud-based application and device management. It allows administrators to deploy software and manage devices remotely, including Windows, macOS, and mobile devices.

    Its main strengths are remote management, cloud-based deployment, and support for multiple device platforms. However, deployments can take longer to appear on devices, and some configuration options differ from or are less extensive than traditional Group Policy settings.

    **When to Use Each Method**

    Group Policy is a strong choice for organizations with an established on-premises Windows domain and computers regularly connected to the local network.

    Intune is better suited for organizations managing remote employees, mobile devices, or computers that do not regularly connect to the corporate network.

    Both tools can complement each other, allowing an organization to manage traditional domain-connected computers while also supporting remote and cloud-managed devices.

---

??? note "4. Reporting, Troubleshooting, and Project Outcome"

    **Deployment Process**

    I first used Group Policy to deploy Google Chrome and 7-Zip to Windows client systems. I created a GPO, linked it to the appropriate organizational unit, configured the software packages, and verified that the applications were installed on the client computers.

    Next, I enrolled the client devices into Microsoft Intune. I used Intune to deploy Microsoft 365 Apps, including Outlook, PowerPoint, Publisher, Microsoft Teams, and Word. I also deployed five Microsoft Store applications: ChatGPT, Minecraft Education, PDFGear, Company Portal, and Microsoft Loop. Finally, I deployed Notepad++ as a Win32 application.

    **Challenges and Troubleshooting**

    One challenge was enrolling some devices into Intune through the Windows Access work or school settings. Even when the correct information was entered, some devices would not connect successfully. I resolved this by selecting the option to "Enroll only in device management," which allowed the devices to enroll.

    Another challenge occurred when applications did not appear on enrolled devices immediately after deployment. I manually synchronized the devices through Intune and allowed time for the deployments to process. After syncing and waiting, the applications appeared successfully.

    **What I Learned**

    This project demonstrated how software deployment helps administrators install and maintain applications across an organization's devices without manually configuring every computer.

    Group Policy provided faster software installation for domain-connected Windows clients, while Intune offered greater flexibility for managing devices remotely. Understanding both methods is useful because organizations may need a combination of traditional on-premises management and modern cloud-based deployment.

    **Project Outcome**

    I successfully deployed software through both Group Policy and Microsoft Intune. The project provided hands-on experience with GPO software deployment, Intune enrollment, Microsoft 365 application deployment, Microsoft Store applications, Win32 application packaging, and troubleshooting deployment issues.
