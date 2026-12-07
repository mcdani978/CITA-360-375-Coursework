# Project #3 – Forward and Reverse Proxy Traffic Control

This project demonstrates the implementation of forward and reverse proxies using Docker and pfSense. The goal was to control outbound internet access, protect an internal web server, and improve visibility into HTTP traffic through application-layer filtering and logging.

??? note "Network Diagram and VM Connectivity"

    This section documents the network architecture and verifies connectivity between the virtual machines before deploying the proxy services.

    ![Project 3 Network Diagram](images/project-3/Screenshot1.png)

    ![Project 3 VM Ping Connectivity](images/project-3/Screenshot2.png)

??? note "Task 1 – Deploy a Forward Proxy (Outbound Traffic)"

    A Squid forward proxy was deployed in Docker to manage internet traffic from internal LAN clients. The proxy listens on port 3128 and allows internal users to access external websites through a controlled connection.

    The Docker command used to deploy the Squid container was:

    ```bash
    docker run -d \
      --name squid-container \
      -e TZ=UTC \
      -p 3128:3128 \
      -v /root/squid:/etc/squid \
      -v squid-logs:/var/log/squid \
      -v squid-cache:/var/spool/squid \
      ubuntu/squid:5.2-22.04_beta
    ```

    **Squid Proxy Deployment**

    ![Squid Proxy Container](images/project-3/Screenshot3.png)

    This screenshot shows the Squid proxy running in Docker. The container is active and listening on port 3128 so client computers can send internet traffic through it.

    **Successful Proxy Access**

    ![Successful Proxy Access](images/project-3/Screenshot4.png)

    This screenshot shows my computer using the Squid proxy to visit example.com. The request passes through the proxy on port 3128, and the webpage loads successfully.

    **Blocked Website**

    ![Blocked Website](images/project-3/Screenshot5.png)

    This screenshot demonstrates the proxy blocking Facebook. Since the domain is not allowed by the proxy configuration, Squid denies the request and displays an error.

    **Squid Proxy Logs**

    ![Squid Proxy Logs](images/project-3/Screenshot6.png)

    This screenshot shows the Squid proxy logs. The logs record website requests and indicate whether traffic is allowed or blocked. In this example, example.com is allowed while Facebook is blocked.

    **Proxy Caching Demonstration**

    ![Squid Cache Logs](images/project-3/Screenshot7.png)

    This screenshot shows Squid successfully caching content. The log entries transition from `TCP_REFRESH_MODIFIED` during the initial request to `TCP_MEM_HIT` on subsequent requests. This demonstrates that repeated requests were served from the cache instead of being retrieved again from the origin server.

    Getting the cache to appear correctly in the logs was one of the more difficult parts of this project. I had to add additional cache settings to the Squid configuration file inside the Debian Docker environment to get it working.

    ![Squid Cache Configuration](images/project-3/Screenshot8.png)

??? note "Task 2 – Deploy a Reverse Proxy (Inbound Traffic)"

    An NGINX reverse proxy was deployed to handle incoming requests from external clients and forward them to an internal backend web server. This setup allows external users to access the website through the reverse proxy without directly exposing the backend server.

    **External Website Access**

    ![External Website Access](images/project-3/Screenshot9.png)

    This screenshot shows me accessing the website from outside the network. The reverse proxy receives my request, forwards it to the backend server, and the webpage loads successfully.

    **Reverse Proxy Access Logs**

    ![Reverse Proxy Logs](images/project-3/Screenshot10.png)

    This screenshot shows the reverse proxy logs. They record external connections and show requests being forwarded to the backend server as the webpage loads.

??? note "Task 3 – Demonstrate Traffic Flow"

    This task demonstrates that both outbound and inbound traffic pass through their respective proxy servers. The proxy logs provide evidence of how requests are handled.

    **Outbound Traffic Through the Forward Proxy**

    ![Outbound Proxy Traffic](images/project-3/Screenshot11.png)

    This screenshot confirms that outbound client traffic is routed through Squid. Both successful and denied requests appear in the logs, demonstrating that the proxy is providing traffic filtering, logging, and access control.

    **Inbound Traffic Through the Reverse Proxy**

    ![Inbound Reverse Proxy Traffic](images/project-3/Screenshot12.png)

    ![External Reverse Proxy Access](images/project-3/Screenshot13.png)

    These screenshots show traffic coming from outside the network through the reverse proxy. I used SUNY Morrisville's VPN through FortiClient and entered the public IP address in my browser. The website loaded successfully, while the logs recorded my request. This provides evidence that the request passed through the reverse proxy to reach the backend web server.

    **Where Traffic Inspection Occurs**

    Inspection occurs at both proxy servers:

    - **Forward Proxy (Squid):** Inspects outbound requests from internal clients and can allow or block website requests before they reach the internet.
    - **Reverse Proxy (NGINX):** Handles inbound requests from external users and forwards them to the backend server, providing another layer of security and traffic control.

??? note "Task 4 – Application-Layer Filtering"

    Application-layer filtering provides more detailed control over network traffic by examining information such as website domains and URLs.

    **Custom Proxy Error Message**

    ![Custom Proxy Error Message](images/project-3/Screenshot14.png)

    This screenshot shows a custom error message configured for example.com. I originally attempted to create a custom message for Facebook, but ran into configuration issues. I used example.com instead to demonstrate the custom error page.

    **Layer 4 vs. Layer 7 Filtering**

    **Layer 4 filtering** controls network traffic based on information such as IP addresses, protocols, and port numbers. It does not examine the actual application content being transmitted.

    **Layer 7 filtering** examines application-level information, such as HTTP requests, website domains, and URLs. This allows more specific access controls, such as blocking individual websites rather than relying only on IP addresses or ports.

??? note "Task 5 – Analysis and Reflection"

    **Why Use a Forward Proxy?**

    A forward proxy controls traffic going from users inside a network to the internet. It acts as an intermediary between the user and the destination website. This allows administrators to block certain websites, monitor browsing activity through logs, and improve security by restricting access to potentially harmful websites.

    **Why Use a Reverse Proxy?**

    A reverse proxy controls incoming traffic from outside the network to an internal server. It sits in front of the backend server and forwards requests to it. This helps protect the backend by preventing external users from connecting to it directly. It also provides a centralized point for managing incoming traffic and can improve reliability when handling multiple requests.

    **Advantages of Application-Level Inspection**

    Application-level inspection examines the actual content and details of network requests, such as the website or URL being requested. This provides more control than filtering based only on IP addresses or port numbers. Administrators can use it to restrict specific websites and improve network security.

    **Performance Impact of Caching**

    Caching can improve performance by saving copies of frequently requested content. When the same content is requested again, it may be served from the cache instead of being downloaded from the original server. This can reduce loading times and external network traffic.

    However, caching must be configured correctly. Improper cache configuration can introduce security risks, including cache poisoning, where an attacker attempts to place malicious or incorrect content into a cache.

    **Project Reflection**

    Overall, setting up the Squid proxy and blocking a domain were not too difficult. Getting the caching functionality to appear correctly in the logs was a real challenge. I eventually got it working by adding additional cache settings to the Squid configuration file inside the Debian Docker environment, as shown in the screenshots.

    The hardest part of this lab was getting the reverse proxy to work with external traffic. After working through the configuration during an office-hour meeting, I was able to get it functioning. Once the reverse proxy was working, the remaining parts of the lab were much easier to complete.

    This project helped me better understand how forward proxies, reverse proxies, application-layer filtering, logging, and caching can be used together to manage and secure network traffic.

??? note "Grading Rubric"

    | Criteria | Points |
    |---|---:|
    | Forward Proxy Implementation | 25 |
    | Reverse Proxy Implementation | 25 |
    | Traffic Flow Demonstration | 20 |
    | Application-Level Filtering | 20 |
    | Documentation & Analysis | 10 |
    | **Total** | **100** |