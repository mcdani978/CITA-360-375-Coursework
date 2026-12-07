&nbsp;

# Project 6 - PowerShell Automation with Chocolatey







??? note "1. Project Selection and Initial Attempt"



    For this project, I initially attempted Track B, Option B-3: EDR API Dashboard. However, I was unable to get the required PowerShell script working correctly. After troubleshooting, I decided to switch to Track A, Option A-5: Chocolatey-Based Gold Image Script.



    This option focused on automating the setup of a Windows environment using PowerShell and Chocolatey.



---



??? note "2. PowerShell Gold Image Script"



    I created a PowerShell script named `gold-image.ps1` and emailed it to myself so I could access it from a Windows virtual machine.



    The script was designed to perform several setup tasks automatically:



    - Enable PowerShell script execution.

    - Install Chocolatey, a Windows package manager.

    - Install three applications using Chocolatey.

    - Set Google Chrome as the default browser through the Windows Registry.

    - Restart the computer after completing the setup.



    **PowerShell Script**



    !![Gold Image PowerShell Script](images/project-6/Screenshot1.png)



---



??? note "3. Running the Script and Troubleshooting"



    I opened PowerShell in the directory containing the script and attempted to run it using `.\gold-image.ps1`. Running the script by itself produced an execution error.



    I had to run an additional PowerShell command to allow the script to execute before launching it. After applying the required command, the script ran successfully.



    **Executing the PowerShell Script**



    !![PowerShell Script Execution](images/project-6/Screenshot2.png)



    **Script Output and Restart**



    The script completed its setup process and restarted the virtual machine. Because the computer restarted before I could capture the full PowerShell output, I was unable to preserve the complete output in this screenshot.



    !![Script Output and Computer Restart](images/project-6/Screenshot3.png)



---



??? note "4. Verifying Installed Applications"



    After the computer restarted, I checked the virtual machine to verify that the applications had been installed.



    **Installed Applications**



    !![Installed Applications - Screenshot 4](images/project-6/Screenshot4.png)



    !![Installed Applications - Screenshot 5](images/project-6/Screenshot5.png)



---



??? note "5. GitHub Repository and Project Reflection"



    **GitHub Repository**



    I uploaded the PowerShell script to GitHub using GitHub Desktop. The repository also includes a README file explaining the purpose of the script and how to use it.



    [View the Project 6 GitHub Repository](https://github.com/mcdani978/Cita360Assignment6Script.git)



    **What I Learned**



    This project taught me how to write and run a PowerShell script to automate the setup of a Windows environment using Chocolatey. I also learned how to adjust execution policies, troubleshoot script errors, and verify installed software using command-line tools.



    Additionally, I gained experience documenting and sharing my work through GitHub for professional and academic use.



    Although I was unable to complete my original B-3 EDR API Dashboard attempt, I learned from troubleshooting it before switching to A-5. The experience helped me better understand PowerShell scripting and the importance of adapting when an approach does not work as expected.



    **Project Outcome**



    I successfully created and ran a PowerShell automation script that installed Chocolatey, deployed applications, configured the default browser, and restarted the Windows virtual machine.



