# Project #6: Securely Connecting On-Premises LAN to Azure Cloud via Site-to-Site VPN (100 pts)



This project demonstrates a hybrid network connecting an existing on-premises environment to Microsoft Azure using an encrypted site-to-site IPsec VPN. The implementation reuses the existing pfSense infrastructure and provides secure access to an Azure-hosted virtual machine and web service without exposing Remote Desktop to the public internet.



??? note "1. Hybrid Network Diagram"



    This diagram shows the existing on-premises LAN and DMZ, pfSense firewall, encrypted VPN tunnel, Azure Virtual Network, Azure VPN Gateway, and Azure virtual machine.



    ![Project 6 Hybrid Network Diagram](images/project-6/Screenshot1.png)



??? note "2. Azure Configuration"



    This section documents the Azure networking infrastructure created to support the site-to-site VPN connection.



    **Virtual Network (VNet)**



    ![Azure Virtual Network](images/project-6/Screenshot2.png)



    **VNet Subnets**



    ![Azure Subnets](images/project-6/Screenshot3.png)



    **Azure VPN Gateway**



    ![Azure VPN Gateway](images/project-6/Screenshot4.png)



    **Local Network Gateway**



    ![Azure Local Network Gateway](images/project-6/Screenshot5.png)



    **Network Security Group (NSG) Rules**



    ![Azure NSG Rules](images/project-6/Screenshot6.png)



    The Azure VNet uses the address space `10.3.0.0/16`. The Azure VM is located at `10.3.0.4`. The Local Network Gateway represents the on-premises network, allowing Azure to identify and route traffic through the VPN connection.



??? note "3. Site-to-Site VPN Configuration"



    The site-to-site VPN connects the existing pfSense firewall to the Azure VPN Gateway using IPsec.



    **pfSense IPsec Configuration**



    ![pfSense IPsec Configuration](images/project-6/Screenshot7.png)



    **VPN Tunnel Status**



    ![VPN Tunnel Status](images/project-6/Screenshot8.png)



    **Encryption and Authentication**



    The VPN uses AES256 encryption to protect data traveling between the on-premises network and Azure. SHA256 provides integrity checking to help ensure data is not modified during transmission. A pre-shared key is used for authentication so both VPN endpoints can verify each other before establishing the connection.



??? note "4. Secure Access Validation"



    This section demonstrates access to Azure resources from the on-premises network through the VPN tunnel.



    **Remote Desktop Connection to Azure VM**



    ![RDP Session from On-Premises LAN](images/project-6/Screenshot9.png)



    **Azure-Hosted Web Service**



    ![Azure Web Service](images/project-6/Screenshot10.png)



    **Network Security Group - RDP Access Restrictions**



    ![NSG RDP Restrictions](images/project-6/Screenshot11.png)



    The NSG rules restrict inbound Remote Desktop traffic on TCP port 3389 to the private network `192.168.0.0/16`. This prevents unrestricted public internet access to RDP.



    **Testing RDP from a Personal Computer**



    ![Public RDP Access Test](images/project-6/Screenshot12.png)



    This test demonstrates that Remote Desktop is not accessible through the public internet. Access is intended to occur through the private VPN connection.



    **Additional NSG Rules**



    ![Additional NSG Rules](images/project-6/Screenshot13.png)



??? note "5. Connectivity Testing and Routing"



    **vmPing Connectivity Results**



    ![vmPing Results](images/project-6/Screenshot14.png)



    **Azure-to-On-Premises Reachability**



    ![Azure to On-Premises Reachability](images/project-6/Screenshot15.png)



    **Routing Behavior**



    The on-premises and Azure networks communicate through the encrypted VPN tunnel. When a device on the on-premises LAN sends traffic to Azure, pfSense routes the traffic through the VPN instead of sending it directly across the public internet.



    Azure receives the traffic within its virtual network (`10.3.0.0/16`) and delivers it to the appropriate destination, such as the virtual machine at `10.3.0.4`.



    This allows the two networks to communicate as connected private environments while maintaining separate IP address ranges.



??? note "6. Security and Architecture Analysis"



    **Benefits of a Hybrid Cloud VPN**



    A hybrid cloud VPN allows an on-premises network and Azure to communicate securely through an encrypted tunnel instead of relying on publicly exposed services. This protects traffic traveling between networks such as `192.168.0.0/16` and `10.3.0.0/16`.



    It also allows users to access Azure resources, including the virtual machine at `10.3.0.4`, as though they were connected to a private network. Organizations can retain important local infrastructure while using cloud resources for additional storage, computing power, and application hosting.



    **Risks of Exposing RDP Publicly**



    Exposing Remote Desktop Protocol (RDP) to the public internet creates an opportunity for unauthorized users to attempt connections and attack the system. Restricting TCP port 3389 to trusted private networks and VPN traffic reduces this exposure.



    **Like-Device VPN vs. Dissimilar-Device VPN**



    In Project 5, the VPN connected two pfSense firewalls using IPsec. Because both endpoints used the same platform, their Phase 1, Phase 2, and encryption settings were configured in similar interfaces.



    Project 6 uses a dissimilar-device VPN connection between pfSense and the Microsoft Azure VPN Gateway. Azure manages some networking and gateway functions differently, while pfSense requires its own manual configuration. Both sides still need matching VPN parameters, but the settings are managed through two different platforms.



    This makes Project 6 more representative of real-world hybrid cloud environments, where organizations connect traditional network infrastructure to cloud networking services.



    **Trade-Offs of a Hybrid Design**



    A hybrid network provides access to cloud resources while allowing an organization to maintain its existing on-premises infrastructure. However, it introduces additional complexity because administrators must manage both local firewall settings and Azure networking resources.



    Troubleshooting can also become more difficult because problems may involve routing, VPN configuration, gateway provisioning, or cloud firewall rules.



??? note "7. Troubleshooting and Project Reflection"



    **Campus Network and DNS Problems**



    The lab was especially challenging because campus network and Cloudflare issues affected the virtual machine environments. My hosted website also became unavailable during this period.



    I eventually discovered that the DNS settings on my Debian Docker environment had changed. I corrected the DNS configuration by editing `/etc/resolv.conf` using nano. Finding the cause took considerable troubleshooting.



    **Azure Region Restrictions**



    At the beginning of the Azure setup, I encountered a location policy that prevented me from creating resources in East US. Other students had success using East US 2, while I eventually got the resources working by selecting North Central US.



    **VPN Connection and WAN IP Issues**



    Initially, the VPN tunnel between pfSense and Azure showed a status of "Not connected." The Phase 1 and Phase 2 settings did not fully match between the two endpoints.



    Another issue involved the WAN/public IP address configured in pfSense and Azure. After correcting the WAN IP to `135.232.229.207`, the tunnel began establishing properly.



    Later, campus network disruptions caused the WAN address to change again. I had to identify the new address and update the Azure configuration. Once the correct WAN IP was entered, vmPing connectivity finally worked.



    **Phase 2 and Routing Problems**



    I also experienced routing issues when attempting to reach the Azure VM at `10.3.0.4`. The traffic selectors and subnet ranges were not aligned correctly between the on-premises network (`192.168.0.0/16`) and Azure (`10.3.0.0/16`).



    Phase 2 encryption and Perfect Forward Secrecy (PFS) settings also required adjustment to match Azure. After correcting the settings to use AES256, SHA256, and the appropriate PFS configuration, traffic began passing through the tunnel.



    **Reflection**



    This was one of the most challenging projects because it involved coordinating an existing on-premises network with a separate cloud networking environment. I learned how important it is to verify public IP addresses, routing, subnet configurations, encryption settings, and firewall rules on both sides of a VPN connection.



    The experience also showed me how real-world hybrid cloud environments can be difficult to troubleshoot when problems occur across multiple systems and platforms.



??? note "Grading Rubric"



    | Criteria | Points |
    |---|---:|
    | Network & Azure Infrastructure Configuration | 20 |
    | VPN Tunnel Setup (Encrypted & Stable) | 25 |
    | Secure Azure Service Access (No Public RDP) | 20 |
    | Connectivity Validation | 15 |
    | Documentation & Diagram | 20 |
    | **Total** | **100** |


