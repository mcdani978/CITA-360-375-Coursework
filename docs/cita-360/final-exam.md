
# Final Exam

&nbsp;

??? note "1. Software Deployment via Group Policy"

    For Task 1, I deployed Google Chrome using Group Policy. I placed the Chrome MSI installer in a shared folder with the appropriate permissions, created and configured a Group Policy Object, and linked the policy to the appropriate organizational unit.

    **MSI Installer in Shared Folder**

    ![Chrome MSI in Shared Folder](images/final-exam/Screenshot1.png)

    **GPO Configuration**

    ![Chrome MSI GPO Configuration](images/final-exam/Screenshot2.png)

    ![Software Deployment Policy](images/final-exam/Screenshot3.png)

    **Installation Verification**

    ![Google Chrome Installed on Client](images/final-exam/Screenshot4.png)

---

??? note "2. Software Deployment via PDQ Deploy"

    For Task 2, I attempted to use PDQ Deploy to install an application. I was able to begin working through the deployment process, but I did not get the deployment fully completed during the exam period.

    **PDQ Deploy Progress**

    ![PDQ Deploy Setup](images/final-exam/Screenshot5.png)

---

??? note "3. Group Policy Configuration - Network Drive Mapping"

    For Task 3, I configured Group Policy drive mapping for the network share `\\dc\finalexam`. I worked on creating the drive mapping policy and testing access from the client machine.

    I encountered a permissions issue during testing. The password `cita361` worked on the server but was not accepted when I attempted to access the share from the client machine.

    **Drive Mapping Configuration and Testing**

    ![Drive Mapping Screenshot 6](images/final-exam/Screenshot6.png)

    ![Drive Mapping Screenshot 7](images/final-exam/Screenshot7.png)

    ![Drive Mapping Screenshot 8](images/final-exam/Screenshot8.png)

    ![Drive Mapping Screenshot 9](images/final-exam/Screenshot9.png)

---

??? note "4. PowerShell Scripting and Automation"

    For Task 4, I wrote a PowerShell script intended to create an Active Directory user, create two organizational units named Finance and IT, and install Notepad++ using winget.

    The script included functions, comments, Write-Host confirmation messages, and try/catch blocks for error handling.

    I attempted to run the script from the client machine, but it did not complete successfully. I was unable to fully troubleshoot and verify all three required operations within the two-hour exam period.

    **PowerShell Script**

    ```powershell
    # PowerShell Script to Create AD User, OUs, and Install Software
    # Ensure to run as administrator and with appropriate AD permissions

    function Create-ADUser {
        try {
            Write-Host "Creating new AD User..."
            New-ADUser -SamAccountName "JohnDoe" `
                       -UserPrincipalName "JohnDoe@mcdan1978.local" `
                       -Name "John Doe" `
                       -GivenName "John" `
                       -Surname "Doe" `
                       -DisplayName "John Doe" `
                       -Password (ConvertTo-SecureString "Password123!" -AsPlainText -Force) `
                       -AccountPassword (ConvertTo-SecureString "Password123!" -AsPlainText -Force) `
                       -Enabled $true `
                       -PassThru
            Write-Host "AD User 'John Doe' created successfully."
        } catch {
            Write-Host "Error creating AD User: $_"
        }
    }

    function Create-OUs {
        try {
            Write-Host "Creating Organizational Units (Finance and IT)..."

            New-ADOrganizationalUnit -Name "Finance" -Path "DC=mcdan1978,DC=local" -ProtectedFromAccidentalDeletion $true
            Write-Host "Organizational Unit 'Finance' created successfully."

            New-ADOrganizationalUnit -Name "IT" -Path "DC=mcdan1978,DC=local" -ProtectedFromAccidentalDeletion $true
            Write-Host "Organizational Unit 'IT' created successfully."

        } catch {
            Write-Host "Error creating Organizational Units: $_"
        }
    }

    function Install-Software {
        try {
            Write-Host "Installing Notepad++ using winget..."
            winget install --id Notepad++ Notepad++ --silent
            Write-Host "Notepad++ installed successfully."
        } catch {
            Write-Host "Error installing Notepad++: $_"
        }
    }

    Write-Host "Starting the script execution..."

    Create-ADUser
    Create-OUs
    Install-Software

    Write-Host "Script execution completed."
    ```

    **Script Execution Attempt**

    ![PowerShell Script Execution Result](images/final-exam/Screenshot10.png)

---

??? note "5. Final Reflection"

    **1. What went well during this exam?**

    Task 1 went well during this exam. I was able to deploy Google Chrome through Group Policy and verify that it installed on the client machine. Tasks 2, 3, and 4 did not go as planned. With more time, I believe I could have completed them, but the two-hour exam period made it difficult to finish and troubleshoot everything.

    **2. What was the most challenging part, and how did you troubleshoot it?**

    One of the biggest challenges was forgetting my server password. I had to access the Windows Boot Manager and work through the recovery process to regain access. This took time away from completing the other exam tasks.

    ![Windows Boot Manager Password Recovery](images/final-exam/Screenshot11.png)

    **3. Of the three tools used (GPO, PDQ, PowerShell), which one do you see as most practical in a real IT environment and why?**

    I see Group Policy and PowerShell as the most practical tools in a real IT environment. Group Policy is useful for centrally managing computers and user settings, while PowerShell provides automation and flexibility for administrative tasks. PDQ Deploy seems more like a third-party solution and was more difficult for me to get working during the exam.

    **4. If you had to deploy to 100+ machines, what would you automate or do differently?**

    If I had to deploy to more than 100 machines, I would use Windows Autopilot and Intune. This would make device setup and application deployment easier to manage at scale while also providing a simpler setup experience for users.

---

??? note "6. Exam Instructions, Submission Checklist, and Grading Rubric"

    **Task 5 – Documentation and Reflection (20 pts)**

    **Objective:** Reflect on the exam process and demonstrate an understanding of the tools used throughout the semester.

    The exam required a Microsoft Loop workspace containing written responses to four reflection questions. The completed Loop workspace link must be submitted in Brightspace.

    **Final Checklist**

    - [x] Task 1: Group Policy software deployment screenshots
    - [x] Task 2: PDQ Deploy screenshots
    - [x] Task 3: Drive mapping GPO screenshots
    - [x] Task 4: PowerShell script and execution screenshot
    - [x] Task 5: Reflection written in Microsoft Loop
    - [x] Final Step: Submit Loop workspace link in Brightspace

    **Final Exam Grading Rubric (100 Points)**

    | Task | Grading Criteria | Points |
    |---|---|---:|
    | Task 1: Group Policy Software Deployment | MSI selected and shared with proper permissions | 5 |
    | | GPO correctly configured to assign or publish software | 10 |
    | | Software successfully installed on client | 5 |
    | **Task 1 Total** | | **20** |
    | Task 2: PDQ Deploy | PDQ package correctly created and targets appropriate software | 10 |
    | | Deployment successfully executed and verified | 10 |
    | **Task 2 Total** | | **20** |
    | Task 3: Group Policy Drive Mapping | GPO correctly configured for drive mapping | 10 |
    | | Mapped drive appears on client system | 10 |
    | **Task 3 Total** | | **20** |
    | Task 4: PowerShell Scripting | Script includes AD user, OUs, and winget installation | 5 |
    | | AD user creation works and is confirmed | 5 |
    | | OU creation works and is confirmed | 5 |
    | | Software installation using winget succeeds | 5 |
    | | Bonus: Comments, Write-Host, and try/catch blocks | +2 |
    | **Task 4 Total** | | **20 (22 max)** |
    | Task 5: Documentation and Reflection | Four clear and thoughtful reflection responses | 20 |
    | **Final Exam Total** | | **100** |

    **Submission Requirements**

    - Add all written responses directly to the Microsoft Loop workspace.
    - Keep the workspace clearly labeled and organized.
    - Submit the Loop workspace link in Brightspace.




