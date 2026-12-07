# Project 2 - Demonstration of Firewall Access Control

This project builds on the three-interface firewall design from Project 1. The goal was to make a web service hosted in the DMZ accessible from the outside network while maintaining firewall restrictions and network segmentation.

The project uses pfSense, Docker, and Nginx to demonstrate NAT port forwarding, firewall access control, and controlled access to a DMZ-hosted web service.

??? note "1. Network Diagram"

    The network maintains three separate security zones:

    - **LAN:** Trusted internal network.
    - **DMZ:** Semi-trusted network hosting the Nginx web server.
    - **WAN:** Untrusted external network.

    The Nginx service is hosted at `10.10.0.5` in the DMZ. External TCP traffic arriving on WAN port `4321` is forwarded to the DMZ server on port `80`.

    ![Project 2 network diagram](images/project-2/Screenshot1.png)

??? note "2. VM Ping Connectivity Validation"

    Before configuring external access, internal connectivity was checked to confirm that the network interfaces, routing, and segmentation were functioning as intended.

    These tests helped verify communication between the virtual machines and the firewall before exposing the web service through NAT.

    ![VM ping connectivity validation](images/project-2/Screenshot2.png)

??? note "3. Firewall and NAT Configuration"

    **WAN NAT Port Forwarding**

    The NAT port-forward rule allows external TCP traffic arriving on the WAN interface at port `4321` to be translated and forwarded to the internal DMZ web server at `10.10.0.5` on port `80`. This enables controlled public access to the Nginx service.

    ![WAN NAT port forwarding rule](images/project-2/Screenshot3.png)

    **WAN Firewall Rules**

    The WAN firewall rules control which traffic is allowed to reach the firewall from outside the network.

    - **Rule 1 – Allow HTTPS (Port 443):** Allows HTTPS traffic to enter the firewall.
    - **Rule 2 – Allow HTTP (Port 80):** Allows HTTP traffic to enter the firewall.
    - **Rule 3 – NAT Allow_Nginx_TCP_4321:** Allows external users to reach the Nginx service through the configured port-forwarding rule.
    - **Rule 4 – Allow Ping (ICMP):** Allows devices to ping the firewall to check connectivity.

    ![WAN firewall rules](images/project-2/Screenshot4.png)

    **DMZ Firewall Rules**

    The DMZ rules help control communication between the semi-trusted DMZ and other networks.

    - **Rule 1 – Allow DMZ outbound internet traffic:** Allows DMZ devices to initiate outbound internet connections for activities such as downloading updates.
    - **Rule 2 – Block DMZ to LAN:** Prevents devices in the DMZ from accessing the trusted LAN, helping protect internal systems if a DMZ service is compromised.

    ![DMZ firewall rules](images/project-2/Screenshot5.png)

    **LAN Firewall Rules**

    The LAN rules preserve normal internal network access while maintaining administrative access to the firewall.

    - **Rule 1 – Anti-Lockout Rule:** Helps ensure that administrators can continue accessing the firewall management interface from the LAN.
    - **Rule 2 – Default allow LAN to any rule (IPv4):** Allows LAN devices to communicate with other networks using IPv4.
    - **Rule 3 – Default allow LAN IPv6 to any rule:** Allows LAN devices to communicate with other networks using IPv6.

    ![LAN firewall rules](images/project-2/Screenshot6.png)

??? note "4. Nginx Deployment"

    Nginx was deployed in the DMZ using Docker. The container listens internally on port `80`, while Docker maps host port `4321` to the container's port `80`.

    The following commands were used to create the website content and launch the container:

    ```bash
    mkdir -p "$PWD/nginx_site"
    echo "Hello from nginx on 4321" > "$PWD/nginx_site/index.html"

    docker rm -f nginx4321 2>/dev/null

    docker run -d \
      --name nginx4321 \
      -p 4321:80 \
      -v "$PWD/nginx_site:/usr/share/nginx/html:ro" \
      --restart unless-stopped \
      nginx:alpine
    ```

    **Docker Deployment**

    ![Nginx Docker deployment](images/project-2/Screenshot7.png)

    **Running Container**

    ![Running Nginx container](images/project-2/Screenshot8.png)

    **Internal Access Test**

    The Nginx service was tested from the internal network to confirm that it was responding before relying on external NAT access.

    ![Internal Nginx access test](images/project-2/Screenshot9.png)

    **External Access Test**

    External access was tested through the WAN address using port `4321`, demonstrating the configured port-forwarding path to the DMZ web server.

    ![External Nginx access test](images/project-2/Screenshot10.png)

??? note "5. Access Control Validation"

    The final tests demonstrated that the Nginx service could be reached through the intended WAN port while network segmentation remained in place.

    This configuration enforces least privilege by permitting the required Nginx service through the configured WAN-to-DMZ port forward, blocking WAN access to the LAN, and preventing unrestricted DMZ-to-LAN communication. The firewall rules limit unnecessary access and help reduce the network's attack surface.

    **External User Access**

    ![External user accessing Nginx](images/project-2/Screenshot11.png)

    **LAN Segmentation**

    The LAN remained separated from the untrusted WAN network while retaining its intended internal connectivity.

    ![LAN segmentation validation](images/project-2/Screenshot12.png)

    **DMZ Restrictions**

    The DMZ-to-LAN restriction was configured to prevent the web server network from freely accessing trusted internal systems.

    ![DMZ restriction validation](images/project-2/Screenshot13.png)

??? note "6. Troubleshooting"

    Most of the project was completed without major issues. The more challenging parts were configuring the NAT rule and establishing the appropriate DMZ restrictions.

    While cleaning up redundant firewall rules, I accidentally deleted an important rule. I used an earlier screenshot to identify the missing configuration and restore it. I also spent additional time checking the DMZ lockdown rules to make sure the intended traffic was permitted without allowing unnecessary access.

??? note "7. Reflection"

    Compared with Project 1, this project added a publicly accessible web service hosted in the DMZ. I deployed another webpage using Debian and Docker with Nginx, configured port forwarding through NAT, and added firewall restrictions to control communication between network segments.

    The most challenging part was configuring the NAT rule and restrictive firewall rules. I also learned the importance of documenting firewall configurations before making changes, since an earlier screenshot helped me recover a rule I had accidentally removed.

    This project demonstrated how organizations use perimeter firewalls, NAT, port forwarding, and network segmentation to provide public access to selected services while protecting trusted internal systems. Hosting public-facing services in a DMZ and restricting communication with the LAN helps reduce the potential impact of a compromised service.





