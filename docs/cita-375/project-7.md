# Project #7: Centralized Authentication with RADIUS and Remote Access VPN



??? note "1. Updated Network Diagram"



    This diagram shows the on-premises LAN, DMZ, pfSense firewall, NPS server, VPN clients, and the traffic paths used throughout the project.



    ![Project 7 Network Diagram](images/project-7/Screenshot1.png)



??? note "2. Microsoft NPS (RADIUS) Configuration"



    **RADIUS Client Configuration**



    This screenshot shows pfSense configured as a RADIUS client on the NPS server.



    ![RADIUS Client Configuration](images/project-7/Screenshot2.png)



    **Network Policy Configuration**



    The following screenshots document the NPS network policies used to control VPN authentication and access.



    ![NPS Network Policy 1](images/project-7/Screenshot3.png)



    ![NPS Network Policy 2](images/project-7/Screenshot4.png)



    ![NPS Network Policy 3](images/project-7/Screenshot5.png)



    **Policy Logic**



    This policy controls who is allowed to connect to the VPN. Only users in the Morrisville VPN users group can successfully authenticate and gain access. If a user is not in that group, the connection is denied automatically.



    **Successful RADIUS Authentication Test**



    The OpenVPN GUI was not working correctly, so I performed the connection test through Command Prompt instead.



    ![RADIUS Authentication Test](images/project-7/Screenshot6.png)



    ![Successful RADIUS Authentication](images/project-7/Screenshot7.png)



    **NPS Event Viewer Confirmation**



    Event ID 6272 in the NPS server's Event Viewer confirms a successful network access authentication.



    ![NPS Event Viewer Successful Authentication](images/project-7/Screenshot8.png)



??? note "3. pfSense RADIUS Integration (Administrative Authentication)"



    **RADIUS Server Configuration**



    This screenshot shows the RADIUS server configured in pfSense.



    ![pfSense RADIUS Server Configuration](images/project-7/Screenshot9.png)



    **Authentication Manager Settings**



    These settings configure pfSense to use RADIUS for administrative authentication while retaining the local administrator account as a backup.



    ![pfSense Authentication Manager](images/project-7/Screenshot10.png)



    **Successful Administrative Login**



    This screenshot demonstrates a successful pfSense administrative login using RADIUS credentials.



    ![Successful RADIUS Administrative Login](images/project-7/Screenshot11.png)



    **Successful VPN Login**



    The OpenVPN GUI was not working correctly, so I used Command Prompt to establish the VPN connection.



    ![Successful VPN Login](images/project-7/Screenshot12.png)



    **Failed VPN Login**



    This screenshot demonstrates a failed VPN login attempt using Command Prompt.



    ![Failed VPN Login](images/project-7/Screenshot13.png)



??? note "4. Remote Access VPN Configuration"



    **VPN Server Settings**



    The following screenshots document the OpenVPN server configuration on pfSense.



    ![OpenVPN Server Configuration 1](images/project-7/Screenshot14.png)



    ![OpenVPN Server Configuration 2](images/project-7/Screenshot15.png)



    ![OpenVPN Server Configuration 3](images/project-7/Screenshot16.png)



    ![OpenVPN Server Configuration 4](images/project-7/Screenshot17.png)



    ![OpenVPN Server Configuration 5](images/project-7/Screenshot18.png)



    ![OpenVPN Server Configuration 6](images/project-7/Screenshot19.png)



    ![OpenVPN Server Configuration 7](images/project-7/Screenshot20.png)



    ![OpenVPN Server Configuration 8](images/project-7/Screenshot21.png)



    ![OpenVPN Server Configuration 9](images/project-7/Screenshot22.png)



    ![OpenVPN Server Configuration 10](images/project-7/Screenshot23.png)



    ![OpenVPN Server Configuration 11](images/project-7/Screenshot24.png)



    **RADIUS Authentication Integration**



    This screenshot documents the integration between the OpenVPN server and RADIUS authentication.



    ![OpenVPN RADIUS Integration](images/project-7/Screenshot25.png)



    **Client Profile Setup**



    These screenshots show the client profile setup used to connect to the remote access VPN.



    ![VPN Client Profile 1](images/project-7/Screenshot26.png)



    ![VPN Client Profile 2](images/project-7/Screenshot27.png)



    ![VPN Client Profile 3](images/project-7/Screenshot28.png)



    **Encrypted VPN Connection**



    This screenshot provides evidence of the established encrypted VPN connection.



    ![Encrypted VPN Connection](images/project-7/Screenshot29.png)



??? note "5. Network Segmentation and Access Control Validation"



    **VPN Access to the DMZ Resource**



    This screenshot demonstrates a VPN user accessing the required DMZ resource.



    ![VPN Access to DMZ Resource](images/project-7/Screenshot30.png)



    **Controlled LAN Access**



    The VPN configuration permits the `vpnuser` account to access the LAN server network while restricting access to the LAN endpoint/user network. This demonstrates network segmentation and ensures that VPN users only reach authorized resources while being isolated from endpoint/user subnets to reduce lateral movement risk.



    ![Controlled LAN Access](images/project-7/Screenshot31.png)



    **Firewall Rule Configuration**



    This screenshot documents the firewall rules used to control VPN traffic and enforce the intended network access restrictions.



    ![VPN Firewall Rules](images/project-7/Screenshot32.png)



??? note "6. Security Analysis"



    **Benefits of Centralized Authentication**



    Centralized authentication is useful because logins are checked in one place. It makes it easier to control who can access the network and quickly disable accounts when access is no longer needed. It also keeps account management organized instead of spreading accounts across individual systems.



    **Risks of Local-Only Accounts**



    If every device has its own user accounts, account management becomes difficult. Old accounts may not be removed, and users could retain access after they should no longer have it. Local-only accounts also make it harder to track and manage access consistently.



    **Split Tunneling vs. Full Tunneling**



    Split tunneling allows users to access the internet normally while also using the VPN, but it can be less secure because not all traffic passes through the organization's firewall. Full tunneling sends all traffic through the VPN, allowing network security rules to inspect and control that traffic.



    **Why RADIUS Improves Auditability**



    RADIUS provides centralized authentication records, including information about successful and failed login attempts. These logs make it easier to investigate access problems and identify authentication activity.



??? note "7. Troubleshooting and Project Reflection"



    **NPS Policy and Group Membership Issues**



    One of the biggest challenges was configuring the NPS policies correctly. I initially had trouble logging into pfSense with the VPN users' credentials. Even though VPN authentication was successful, pfSense displayed an error saying the user did not have access to the page.



    I eventually discovered that the NPS policy needed a Class attribute matching the group name. Without that attribute, a user belonging to the group could authenticate but still fail to receive the expected administrative access. A reference photo I had taken helped me identify the missing setting.



    **OpenVPN GUI Issues**



    The OpenVPN GUI provided by pfSense was not working correctly, so I established the VPN connection through Command Prompt instead.



    I downloaded the inline configuration file from pfSense, placed it in the OpenVPN client configuration folder, and removed the old configuration. I then opened the configuration file in Notepad and removed the `inline configuration` line.



    I opened Command Prompt as an administrator and navigated to the OpenVPN installation directory:



    ```powershell

    cd "C:\\Program Files\\OpenVPN\\bin"

    ```



    I then started the VPN connection using the configuration file:



    ```powershell

    openvpn.exe --config "C:\\Users\\admin\\OpenVPN\\config\\pfSense-UDP4-1194-administrator.ovpn"

    ```



    This allowed me to establish the VPN connection without relying on the GUI.



    **Firewall and Connectivity Issues**



    Configuring the appropriate firewall rules was another challenge. The rules needed to allow VPN users to reach authorized resources while restricting access to other network segments. Testing and adjusting the rules helped me understand how network segmentation and access policies work together.



    **Lessons Learned**



    This was the most challenging project I completed in CITA 375. Many settings had to match correctly for authentication and connectivity to work. I learned how NPS policies, RADIUS attributes, pfSense authentication, OpenVPN configuration, and firewall rules work together.



    I also learned the importance of troubleshooting methodically and documenting configurations. Despite the difficulties with the OpenVPN GUI and NPS policy settings, I was able to establish the VPN connection and demonstrate centralized authentication and controlled network access.



??? note "8. Grading Rubric"



    | Criteria | Points |
    |---|---:|
    | Microsoft NPS Configuration | 20 |
    | pfSense RADIUS Admin Authentication | 20 |
    | VPN Deployment with RADIUS | 25 |
    | Segmentation & Resource Access Control | 20 |
    | Documentation & Analysis | 15 |
    | **Total** | **100** |


