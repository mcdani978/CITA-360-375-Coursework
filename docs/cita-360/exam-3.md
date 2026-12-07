&nbsp;


# Exam 3 - Group Policy and Intune App Deployment





??? note "1. Group Policy Software Deployment"



    For Task 1, I used Group Policy to deploy a new application to a Windows client machine. I selected an MSI installer, created and configured a Group Policy Object, and assigned it to the appropriate organizational unit.



    **GPO Creation and Configuration**



    ![GPO Creation and Configuration](images/exam-3/Screenshot1.png)



    **OU Linkage**



    ![GPO Linked to Organizational Unit](images/exam-3/Screenshot2.png)



    **Software Installation Verification**



    I checked the target Windows machine to verify that the application was successfully installed through Group Policy.



    ![Software Installation on Target Machine](images/exam-3/Screenshot3.png)



    ![Installed Application Verification](images/exam-3/Screenshot4.png)



---



??? note "2. Microsoft Intune App Deployment"



    For Task 2, I used an existing Microsoft 365 Apps deployment policy in Intune rather than creating a completely new policy. I added additional Microsoft 365 applications to the existing configuration. The arrows in the screenshot identify the applications I added.



    **Intune App Deployment Configuration**



    ![Additional Microsoft 365 Apps Added to Existing Policy](images/exam-3/Screenshot5.png)



    **Application Installation Verification**



    After updating the deployment policy, I checked the test virtual machine to verify that the applications were successfully installed.



    ![Microsoft 365 App Installation](images/exam-3/Screenshot6.png)



    ![Installed Microsoft 365 Applications](images/exam-3/Screenshot7.png)



    ![Additional Application Verification](images/exam-3/Screenshot8.png)



    ![Final Application Installation Verification](images/exam-3/Screenshot9.png)



---



??? note "3. Exam Summary and What I Learned"



    This exam provided additional hands-on experience with deploying applications through both Group Policy and Microsoft Intune.



    For Group Policy, I created and configured a GPO, linked it to an organizational unit, and verified that the application installed on the target Windows machine.



    For Intune, I expanded an existing Microsoft 365 Apps deployment policy by adding additional applications. I then verified that the applications were installed on the test virtual machine.



    This exercise reinforced the differences between traditional on-premises software deployment through Group Policy and cloud-based application deployment through Intune. Both methods allow administrators to centrally manage software installations and reduce the need to configure each device manually.



