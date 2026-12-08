
# CITA 375 - Internet & Intranet Firewalls

A collection of assignments, labs, and technical projects completed under Professor Cronn, showcasing hands-on experience with IT infrastructure and networking. CITA 360 and CITA 375 were among my favorite courses and the work I'm most proud of.

??? note "Project 1 - Three-Interface Firewall Design, Routing & DMZ Deployment"

    This documentation covers the network design, firewall configuration, routing, DMZ deployment, connectivity testing, and troubleshooting completed for the project.

    ## Project Overview

    This project focused on designing and implementing a segmented network using pfSense, configuring routing between network segments, deploying an internal web service in a DMZ, and validating connectivity.

    The network was divided into three security zones:

    - **LAN:** Trusted internal network
    - **DMZ:** Semi-trusted network for hosted services
    - **WAN:** Untrusted external network

    The goal was to establish a functional network and validate its infrastructure before applying more restrictive firewall policies.

    ??? note "1. Network Diagram"

        The network design documents the three firewall interfaces, their IP addressing, routing configuration, and the location of the Nginx web server.

        The diagram should identify:

        - LAN, DMZ, and WAN interfaces
        - IP addresses and subnet boundaries
        - Routing between network segments
        - Nginx server placement in the DMZ
        - Traffic flow between network segments
        - Trust boundaries separating the networks

        **Network diagram screenshot:**

        ![Screenshot 1 - Network diagram](images/project-1/Screenshot1.png)

        *Figure 1: Network diagram showing the segmented network design.*

    ??? note "2. vmPing Connectivity Validation"

        vmPing was used to test connectivity between network devices and verify routing between the internal network segments.

        **Connectivity screenshot:**

        ![Screenshot 2 - vmPing connectivity validation](images/project-1/Screenshot2.png)

        *Figure 2: vmPing results used to evaluate connectivity between network devices.*

        The Windows 10 client was not responding to ping requests in the screenshot. I believed this was a host-level issue because the client's network configuration was set up correctly. This was an important troubleshooting observation during connectivity validation.

    ??? note "3. Firewall Configuration"

        The firewall interfaces and basic rules were configured in pfSense to establish internal connectivity while maintaining separate LAN, DMZ, and WAN network segments.

        **Firewall configuration screenshots:**

        ![Screenshot 3 - Firewall configuration](images/project-1/Screenshot3.png)

        *Figure 3: Firewall configuration.*

        ![Screenshot 4 - Firewall configuration](images/project-1/ScreenShot4.png)

        *Figure 4: Firewall configuration.*

        ![Screenshot 5 - Firewall configuration](images/project-1/ScreenShot5.png)

        *Figure 5: Firewall configuration.*

        ![Screenshot 6 - Firewall configuration](images/project-1/Screenshot6.png)

        *Figure 6: Firewall configuration.*

        ![Screenshot 7 - Firewall configuration](images/project-1/Screenshot7.png)

        *Figure 7: Firewall configuration.*

        ![Screenshot 8 - Firewall configuration](images/project-1/Screenshot8.png)

        *Figure 8: Firewall configuration.*

    ??? note "4. BGP Configuration"

        Border Gateway Protocol (BGP) was included in the routing configuration to support route exchange between network devices.

        The following screenshots document the BGP configuration used in the project.

        ![Screenshot 9 - BGP configuration](images/project-1/Screenshot9.png)

        *Figure 9: BGP configuration.*

        ![Screenshot 10 - BGP configuration](images/project-1/Screenshot10.png)

        *Figure 10: BGP configuration.*

        ![Screenshot 11 - BGP configuration](images/project-1/Screenshot11.png)

        *Figure 11: BGP configuration.*

    ??? note "5. LAN Router Configuration"

        These screenshots document the LAN router configuration used in the network design.

        ![Screenshot 12 - LAN router configuration](images/project-1/Screenshot12.png)

        *Figure 12: LAN router configuration.*

        ![Screenshot 13 - LAN router configuration](images/project-1/Screenshot13.png)

        *Figure 13: LAN router configuration.*

    ??? note "6. DMZ Router Configuration"

        These screenshots document the DMZ router configuration and its role in connecting the segmented network.

        ![Screenshot 14 - DMZ router configuration](images/project-1/Screenshot14.png)

        *Figure 14: DMZ router configuration.*

        ![Screenshot 15 - DMZ router configuration](images/project-1/ScreenShot15.png)

        *Figure 15: DMZ router configuration.*

    ??? note "7. Firewall Rules and Rule Processing"

        Basic **Allow Any** rules were initially used on the LAN and DMZ interfaces to establish connectivity and test the network infrastructure.

        During this stage, the priority was to verify that devices and network segments could communicate before introducing more restrictive security policies.

        **Why Allow Any rules were used**

        Broad rules made it easier to test connectivity and identify configuration problems without restrictive policies blocking required traffic. These rules were used for initial infrastructure validation, not as the final security configuration.

        **How pfSense processes rules**

        pfSense evaluates firewall rules on the interface where traffic enters the firewall. Rules are processed from top to bottom, and the first matching rule determines whether the traffic is allowed or blocked.

        **Why rule order matters**

        A rule placed above another matching rule may determine the outcome before the lower rule is evaluated. More specific rules should therefore be placed in the appropriate order.

        **Preparing for future security restrictions**

        The initial Allow Any rules provide a working baseline for testing. In the next project, these broad rules can be replaced with more specific policies that follow the principle of least privilege.

        WAN port forwarding and public exposure were not required for this project.

    ??? note "8. DMZ Service Deployment - Nginx with Docker"

        A simple Nginx web server was deployed in the DMZ using Docker. The purpose was to host an internal web service and demonstrate how a service can operate in a separate network segment.

        The project required verifying that LAN systems could access the DMZ service without exposing it publicly.

        **Docker commands:**

        ```bash
        mkdir -p "$PWD/nginx_site"
        echo "Hello from nginx" > "$PWD/nginx_site/index.html"

        docker rm -f nginx 2>/dev/null

        docker run -d \
          --name nginx \
          -p 80:80 \
          -v "$PWD/nginx_site:/usr/share/nginx/html:ro" \
          --restart unless-stopped \
          nginx:alpine
        ```

        **Deployment screenshots:**

        ![Screenshot 16 - Nginx Docker deployment](images/project-1/ScreenShot16.png)

        *Figure 16: Nginx and Docker deployment.*

        ![Screenshot 17 - Nginx Docker deployment](images/project-1/Screenshot17.png)

        *Figure 17: Nginx and Docker deployment.*

        ![Screenshot 18 - Nginx Docker deployment](images/project-1/ScreenShot18.png)

        *Figure 18: Nginx and Docker deployment.*

        ![Screenshot 19 - Nginx Docker deployment](images/project-1/ScreenShot19.png)

        *Figure 19: Nginx and Docker deployment.*

    ??? note "9. Troubleshooting"

        During this lab, I encountered several issues because some of my initial interface configurations were incorrect.

        On the DMZ router, for example, I had both the LAN uplink and the DMZ uplink connected at the same time, which caused connectivity problems. I also had several IP addresses configured incorrectly, preventing the networks from communicating properly.

        After troubleshooting, I corrected the network topology. During class, I also received help configuring the remaining components, as several settings still needed to be corrected.

        Although I made several mistakes along the way, the troubleshooting process taught me a lot about proper network design, routing, and firewall configuration. Working through these challenges gave me a much better understanding of how the different components work together.

    ??? note "10. Project Reflection"

        **What did you learn about network segmentation?**

        I learned that segmentation means dividing a network into separate sections so devices are not all directly connected. This makes the network more secure and easier to manage.

        **Why is a DMZ important?**

        A DMZ keeps services such as web servers separate from the internal network. If a service in the DMZ is compromised, this separation helps protect the rest of the network.

        **Why is infrastructure validation important before hardening?**

        Infrastructure validation is important because the network needs to work correctly before restrictive security rules are introduced. Applying security rules too early could block important traffic or prevent administrators from accessing systems.

    ??? note "11. Project Grading Criteria"

        | Grading Category | Points |
        | :--- | ---: |
        | Network Design & Planning | 20 |
        | Firewall Interface Configuration | 20 |
        | Routing Configuration | 15 |
        | DMZ Service Deployment | 15 |
        | Connectivity Validation | 15 |
        | Documentation & Explanation | 15 |
        | **Total** | **100** |

??? note "Project 2 - Demonstration of Firewall Access Control"

    --8<-- "docs/cita-375/project-2.md"

??? note "Project 3 - Forward and Reverse Proxy Traffic Control"

    --8<-- "docs/cita-375/project-3.md"

??? note "Project 4 - Secure Web Resource Deployment with Cloudflare Zero Trust and Azure Authentication"

    --8<-- "docs/cita-375/project-4.md"

??? note "Project 5 - Site-to-Site VPN Implementation Between Headquarters and Branch"

    --8<-- "docs/cita-375/project-5.md"

??? note "Project 6 - Securely Connecting On-Premises LAN to Azure Cloud via Site-to-Site VPN"

    --8<-- "docs/cita-375/project-6.md"

??? note "Project 7 - Centralized Authentication with RADIUS and Remote Access VPN"

    --8<-- "docs/cita-375/project-7.md"

