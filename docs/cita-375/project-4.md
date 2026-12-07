# Project #4 – Secure Web Resource Deployment with Cloudflare Zero Trust and Azure Authentication



This project demonstrates the implementation of a Zero Trust security model using Cloudflare Zero Trust and Microsoft Azure (Entra ID) authentication. The goal was to remove direct public exposure of an internal DMZ web resource and require identity verification before granting access.



??? note "Network Diagram and VM Connectivity"



    This section documents the existing three-interface network architecture and verifies connectivity between virtual machines before implementing Cloudflare Zero Trust.



    ![Project 4 Network Diagram](images/project-4/Screenshot1.png)



    ![Project 4 VM Ping Connectivity](images/project-4/Screenshot2.png)

??? note "Task 1 – Prepare Internal Web Resource"



    **Confirm Internal Web Resource Functionality**



    The first step was confirming that the existing DMZ web resource was functioning internally.



    ![Internal DMZ Web Resource](images/project-4/Screenshot3.png)



    This screenshot proves that my DMZ web resource was accessible internally from a Windows 10 client on the LAN network.



    **Remove Public NAT Exposure**



    I disabled the NAT port forwarding rules that were created in Projects 2 and 3. I chose to disable rather than delete them so they would remain available if needed for troubleshooting.



    ![Disabled NAT Port Forwarding Rules](images/project-4/Screenshot4.png)



    **Verify the Resource Is No Longer Publicly Accessible**



    The following screenshots demonstrate that the internal web resource was no longer accessible through its public IP address after disabling the NAT port forwarding rules.



    ![Public IP Access Test](images/project-4/Screenshot5.png)



    ![Public Access Verification](images/project-4/Screenshot6.png)



??? note "Task 2 – Implement Cloudflare Zero Trust Access"



    **Create a Cloudflare Zero Trust Application**



    I created an application in Cloudflare Zero Trust to control access to my internal web resource.



    ![Cloudflare Zero Trust Application](images/project-4/Screenshot7.png)



    **Configure a Cloudflare Tunnel**



    I configured a Cloudflare Tunnel to provide a secure connection between Cloudflare and my internal web resource.



    ![Cloudflare Tunnel Configuration](images/project-4/Screenshot8.png)



    **Publish the Internal Web Resource Through Cloudflare**



    I purchased the domain jessemcdanie.online through Namecheap and connected it to Cloudflare so the internal web resource could be published through Cloudflare.



    ![Custom Domain Published Through Cloudflare](images/project-4/Screenshot9.png)



    Getting the domain configured and working properly with Cloudflare was one of the more difficult parts of this project.



??? note "Task 3 – Integrate Azure (Entra ID) Authentication"



    **Configure Azure as an Identity Provider**



    I configured Microsoft Azure (Entra ID) as the identity provider for Cloudflare Zero Trust.



    ![Azure Identity Provider Configuration](images/project-4/Screenshot10.png)



    **Require Azure Authentication Before Access**



    I configured the application to require users to authenticate through Azure before they could access the webpage.



    ![Azure Authentication Requirement](images/project-4/Screenshot11.png)



    **Restrict Access to an Approved User**



    I created an access policy that restricts access to my account, mcdani978@morrisville.edu. This ensures that only the specified user is authorized to access the webpage.



    ![Authorized User Access Policy](images/project-4/Screenshot12.png)



    **Demonstrate Authentication and Successful Access**



    The following screenshots document the authentication process and successful access to the protected webpage.



    ![Azure Login Demonstration](images/project-4/Screenshot13.png)



    ![Authentication Demonstration](images/project-4/Screenshot14.png)



    ![Successful Access Demonstration](images/project-4/Screenshot15.png)



    ![Cloudflare Access Verification](images/project-4/Screenshot16.png)



    ![Authenticated Web Resource](images/project-4/Screenshot17.png)



    ![Successful Application Access](images/project-4/Screenshot18.png)



    ![Authenticated Session](images/project-4/Screenshot19.png)



    **Demonstrate Access Denial for an Unauthorized User**



    ![Unauthorized User Access Denied](images/project-4/Screenshot20.png)



    This screenshot demonstrates that an unauthorized user is denied access to the protected webpage.



??? note "Task 4 – Zero Trust Policy Enforcement"



    **Email Domain and User Restriction**



    I created an email-based access policy that restricts access exclusively to mcdani978@morrisville.edu.



    ![Email-Based Access Policy](images/project-4/Screenshot21.png)



    **Why This Improves Security**



    This policy improves security because only users specifically approved by the administrator can access the webpage. Unauthorized users cannot access the resource simply by knowing its address.



    **How This Differs from Firewall-Only Access Control**



    A Cloudflare policy restricting access by email ensures identity-based control at the edge, whereas firewall-only access controls traffic based solely on IP or network parameters without verifying who the user actually is.



??? note "Task 5 – Security Architecture Analysis and Reflection"



    **How Zero Trust Differs from NAT Exposure**



    Zero Trust only allows approved users to access a resource after verifying their identity. NAT exposure provides a way to reach an internal server through a public address, but it does not independently verify who is using the service.



    **Benefits of Identity-Based Access Control**



    Identity-based access control allows administrators to manage access based on who users are. This ensures that only approved individuals can access a system rather than allowing access to anyone who knows the network information.



    **Advantages of Removing Public IP Exposure**



    Removing public IP exposure keeps internal servers from being directly reachable from the internet. It forces access through secure gateways such as Cloudflare, where access policies can verify who is allowed in. This reduces direct exposure to potential attacks and ensures that only authenticated users can reach the service.



    **Trade-Offs**



    Using a cloud provider means relying on that provider to maintain availability and security. Routing traffic through Cloudflare can also introduce additional latency. If the cloud service experiences downtime or other problems, users may temporarily lose access to the protected resource.



    **Project Reflection**



    I struggled through several parts of this homework. Initially, I tried to find a free domain and came across Duck DNS. I created a domain through Duck DNS and attempted to configure it with Cloudflare, but eventually discovered that the setup would not work. I decided to purchase a domain through Namecheap for $0.98 instead: jessemcdanie.online. I then ran into several issues configuring the domain to work properly with Cloudflare.



    I also had trouble getting Cloudflare tunneling to work with the Debian Docker environment, but after troubleshooting, I was eventually able to get it running.



    The most challenging part of the lab was getting an application deployed through Azure to work with Cloudflare. I encountered a token issue and had difficulty identifying the cause. To investigate, I deployed a Kali Linux virtual machine and used Burp Suite to capture and inspect network traffic, which helped me narrow down the problem. I also collected logs and used the testing tools in Cloudflare's Identity Provider settings to investigate further.



    Eventually, I discovered that the redirect URL in Azure had been configured as a single-page application instead of a web application. After correcting that setting, the website finally worked, and I was able to successfully authenticate and gain access. It was incredibly rewarding to finally get everything working after spending so much time troubleshooting.



    One of the biggest security improvements in this lab was the authentication and access control provided by Cloudflare. It allows administrators to decide exactly who is permitted to access an application, rather than leaving it openly accessible to potential threats online. Zero Trust also scales well in larger organizations because access to many users and applications can be managed centrally through a single system.



??? note "Grading Rubric"

    | Criteria | Points |
    |---|---:|
    | Web Resource Preparation | 15 |
    | Cloudflare Zero Trust Implementation | 25 |
    | Azure Authentication Integration | 25 |
    | Zero Trust Policy Enforcement | 15 |
    | Architecture & Security Analysis | 10 |
    | Documentation & Submission | 10 |
    | **Total** | **100** |



