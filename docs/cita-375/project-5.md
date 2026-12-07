# Project #5 – Site-to-Site VPN Implementation Between Headquarters and Branch



This project demonstrates the implementation of a Site-to-Site VPN connection between an existing Headquarters (HQ) network and a newly deployed Branch network. Using pfSense firewalls and IPsec, I established an encrypted connection that allows Branch devices to securely communicate with the Headquarters LAN and DMZ networks. The goal was to provide secure remote connectivity and allow Branch clients to access the existing Nginx web resource hosted in the Headquarters DMZ.



??? note "1. Updated Network Diagram"



    This section documents the updated network architecture, including the existing Headquarters infrastructure and the newly created Branch network. The diagram shows the VPN endpoints, network interfaces, subnets, and traffic flow between the Branch and Headquarters DMZ.



    ![Project 5 Updated Network Diagram](images/project-5/Screenshot1.png)



??? note "2. Branch Site Configuration"



    **Branch Network Addressing**



    I created a new Branch site using a pfSense firewall and a Windows 11 client. The Branch network uses its own addressing scheme so it does not overlap with the existing Headquarters networks.



    | Device | Interface | IP Address | Subnet | Purpose |
    |---|---|---|---|---|
    | Branch pfSense | WAN | 136.204.37.28 | /24 | VPN endpoint |
    | Branch pfSense | LAN | 176.16.1.1 | /30 | Branch gateway |
    | Branch Windows 11 Client | NIC | 176.16.1.2 | /30 | Test host VM |



    **Branch WAN and LAN Configuration**



    ![Branch WAN and LAN Interface Configuration](images/project-5/Screenshot2.png)



    **Addressing Decisions**



    I configured the Branch network with separate WAN and LAN addresses to prevent conflicts with the Headquarters network. The WAN interface uses 136.204.37.28 so the Branch firewall can communicate over the internet and establish the VPN tunnel.



    The Branch LAN uses the 176.16.1.0/30 subnet. This small network provides addresses for the Branch firewall and its Windows 11 test client while keeping the Branch network separate from Headquarters.



??? note "3. Site-to-Site VPN Configuration"



    **VPN Type and Configuration**



    I selected IPsec for the Site-to-Site VPN because it is supported by pfSense and provides encrypted communication between the two firewalls.



    I configured the tunnel using IKEv2 and a pre-shared key for authentication. AES encryption and SHA256 were used to protect the VPN connection. The Phase 2 configuration includes the Headquarters LAN, server network, and DMZ network so the Branch can communicate with the required resources.



    **Branch IPsec Configuration**



    The following screenshot shows the IPsec configuration on the Branch pfSense firewall.



    ![Branch IPsec VPN Configuration](images/project-5/Screenshot3.png)



    **Headquarters IPsec Configuration**



    The following screenshot shows the corresponding IPsec configuration on the Headquarters pfSense firewall.



    ![Headquarters IPsec VPN Configuration](images/project-5/Screenshot4.png)



    **Branch Tunnel Status**



    ![Branch IPsec Tunnel Status](images/project-5/Screenshot5.png)



    **Headquarters Tunnel Status**



    ![Headquarters IPsec Tunnel Status](images/project-5/Screenshot6.png)



    **Encryption and Authentication**



    I used a pre-shared key so both firewalls could authenticate each other before establishing the VPN connection. AES encryption protects the data traveling through the tunnel, while SHA256 provides cryptographic integrity. These settings help protect communication between the two sites while traffic travels across public infrastructure.



??? note "4. Firewall Rules and Routing"



    **Headquarters IPsec Firewall Rules**



    ![Headquarters IPsec Firewall Rules](images/project-5/Screenshot7.png)



    **Branch IPsec Firewall Rules**



    ![Branch IPsec Firewall Rules](images/project-5/Screenshot8.png)



    **Allowed Traffic**



    The firewall rules allow the Branch and Headquarters networks to communicate over the VPN in a controlled way. The Branch is allowed to access the Headquarters LAN client and server networks and send ping requests to test connectivity.



    The Branch is also allowed to access specific services in the Headquarters DMZ, including HTTP, HTTPS, and the Nginx website on port 4321. Traffic that is not specifically permitted remains blocked by the default deny rule.



    **Headquarters Outbound NAT Configuration**



    ![Headquarters Outbound NAT Configuration](images/project-5/Screenshot9.png)



    **Branch Outbound NAT Configuration**



    ![Branch Outbound NAT Configuration](images/project-5/Screenshot10.png)



    **Confirming VPN Traffic Does Not Use WAN NAT**



    These screenshots show the outbound NAT configurations on both firewalls. VPN subnet traffic is routed through IPsec without requiring WAN NAT translation for communication between the Branch and Headquarters networks.



??? note "5. VPN Connectivity Validation"



    **vmPing Connectivity Testing**



    I used vmPing to verify connectivity between the Branch LAN and the Headquarters networks. These tests helped confirm that devices at the two sites could communicate through the established VPN tunnel.



    ![Branch and Headquarters vmPing Connectivity Testing](images/project-5/Screenshot11.png)



    **Branch Access to the Headquarters DMZ Web Resource**



    I tested access to the existing Nginx web resource hosted in the Headquarters DMZ from a client on the Branch network. This confirmed that the Branch could reach the Headquarters web service through the VPN.



    ![Branch Client Accessing Headquarters DMZ Web Resource](images/project-5/Screenshot12.png)



    **Verifying IPsec Tunnel Traffic at the Branch**



    The following screenshot shows the IPsec tunnel status from the Branch firewall. The Phase 2 byte counters increase during communication between the Branch and Headquarters, demonstrating that traffic is passing through the tunnel.



    ![Branch IPsec Traffic Counters](images/project-5/Screenshot13.png)



    **Verifying IPsec Tunnel Traffic at Headquarters**



    This screenshot shows the corresponding tunnel status from the Headquarters firewall. The increasing Phase 2 byte counters provide additional confirmation that the VPN is carrying traffic between both sites.



    ![Headquarters IPsec Traffic Counters](images/project-5/Screenshot14.png)



??? note "6. Troubleshooting and Project Reflection"



    **Phase 1 and Phase 2 Configuration Issues**



    At the beginning of the lab, I made several mistakes while configuring Phase 1 and Phase 2 for IPsec. In Phase 2, I initially entered the remote subnets using the LAN and WAN addresses of the actual Headquarters firewall. After troubleshooting, I realized that the remote networks needed to be the client and server networks connected to the LAN router, along with the DMZ network connected to the DMZ router.



    I also learned that the Phase 2 network definitions on the Headquarters and Branch firewalls needed to match each other correctly. After correcting those settings, the VPN configuration started working properly.



    **Firewall Rule Conflicts**



    I also encountered firewall problems that prevented traffic from passing between the Branch and Headquarters networks. At one point, devices could not ping each other, and I temporarily added an allow-all rule to help identify where traffic was being blocked.



    I discovered that some traffic was only permitted in one direction, so I needed to add rules to allow the required communication in both directions. Some rules were also too restrictive and did not allow protocols such as ICMP, which was necessary for ping testing.



    I also had to make sure the firewall rules were in the correct order so that permitted traffic was not blocked by the default deny rule. After correcting the rules and network definitions, communication through the VPN worked as expected.



    **What I Would Improve in a Real Enterprise Deployment**



    In a real enterprise environment, I would organize the firewall rules more carefully and allow only the exact traffic required for business operations. I would also make the rules more granular to provide better control over which devices and services can communicate.



    I would consider using an enterprise firewall platform with more advanced management features, especially in an environment with a large number of firewall rules and multiple sites.



    **Project Reflection**



    This project helped me understand how Site-to-Site VPN connections can securely connect geographically separate networks. I gained hands-on experience configuring IPsec, matching Phase 1 and Phase 2 settings, creating firewall rules, and troubleshooting routing and connectivity problems.



    One of the biggest lessons was that establishing a VPN tunnel is only part of the process. The correct network definitions, routing, and firewall permissions are also necessary for devices at each site to communicate successfully.



    Overall, this lab demonstrated how an organization can extend its existing network to a new branch office while maintaining secure access to internal resources such as a Headquarters DMZ web server.



??? note "7. Grading Rubric"

    | Criteria | Points |
    |---|---:|
    | Branch Network Setup | 20 |
    | VPN Tunnel Setup (Encrypted & Stable) | 25 |
    | DMZ Resource Access Over VPN | 20 |
    | Connectivity Validation (vmPing & Testing) | 15 |
    | Documentation & Diagram | 20 |
    | **Total** | **100** |

