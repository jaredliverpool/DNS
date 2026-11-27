# DNS
Configured default routing, DNS resolution, and static hostname mappings in Cisco Packet Tracer. Verified network connectivity and analyzed DNS queries, responses, and ICMP traffic using Simulation Mode.


## Platforms Leveraged
- Cisco Packet Tracer

##  Scenario

A small organization requires Internet connectivity and reliable DNS resolution for its internal network. As the network engineer, I am tasked with configuring a default route on the edge router (R1) and implementing Cloudflare's public DNS server (1.1.1.1) across the router and three client workstations.

Additionally, static hostname mappings must be configured on R1 to enable local name resolution. Using Cisco Packet Tracer's Simulation Mode, I will verify connectivity, test internal and external hostname resolution, and analyze DNS and ICMP packet exchanges to better understand the name resolution process. 

<img width="736" height="429" alt="Screenshot 2026-11-27 at 1 17 57 PM (2)" src="https://github.com/user-attachments/assets/589a6640-8035-466b-8486-f41fb3ef7375" />




---

## Steps Taken

### Step 1: Configure a Default Route on R1
I started by configuring a default static route on R1 to allow traffic destined for external networks to be forwarded toward the Internet. I entered the following command in global configuration mode:
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2


I then used the show ip route command to verify that the default route was added to the routing table.

<img width="917" height="846" alt="Screenshot 2026-11-27 at 1 27 24 PM (2)" src="https://github.com/user-attachments/assets/8385775e-4780-47d5-8b3f-16a658857b67" />





### Step 2: Configure DNS on End Devices
Next, I configured PC1, PC2, and PC3 to use Cloudflare's public DNS server (1.1.1.1). I accessed the IP Configuration settings on each PC and entered the DNS server address. This allows the devices to resolve domain names into IP addresses.

<img width="1920" height="1080" alt="Screenshot 2026-11-27 at 1 35 48 PM (2)" src="https://github.com/user-attachments/assets/db8f2d98-f716-4ad9-9921-deb0f4afa25e" />




### Step 3: Configure DNS on R1
After configuring the end devices, I configured R1 to use the same DNS server by entering the following command:
R1(config)# ip name-server 1.1.1.1. This allows R1 to perform DNS lookups when resolving hostnames that are not already in its local host table. I then created static host entries on R1 for the router and all three PCs using the ip host command. This allows R1 to resolve locally configured hostnames without querying an external DNS server. I used the show hosts command to verify the configured host entries.


<img width="456" height="116" alt="Screenshot 2026-11-27 at 1 42 23 PM (2)" src="https://github.com/user-attachments/assets/6fdb16c3-7790-4ebd-a5f0-0893883749b1" />
<img width="858" height="332" alt="Screenshot 2026-11-27 at 2 05 23 PM (2)" src="https://github.com/user-attachments/assets/4c000ee8-032e-4afc-9ed5-ea8315acd782" />






### Step 4: Verify Local Hostname Resolution
To test the static host entries, I initiated a ping from R1 to PC1 using its hostname instead of its IP address.
R1# ping PC1


The purpose of this test was to verify that R1 could resolve PC1's hostname using its local host table and establish connectivity.

<img width="821" height="149" alt="Screenshot 2026-11-27 at 1 45 01 PM (2)" src="https://github.com/user-attachments/assets/34b92d12-f977-438e-b370-d8002e2ee35e" />



### Step 6: Analyze DNS and ICMP Traffic
For the final step, I switched Cisco Packet Tracer to Simulation Mode and initiated a ping to youtube.com from PC1.
C:\> ping youtube.com


I used the Simulation Event List to examine the DNS query and response process, followed by the ICMP traffic. This helped me understand how a device resolves a domain name into an IP address before attempting to communicate with the destination.

<img width="823" height="657" alt="Screenshot 2026-11-27 at 1 54 23 PM (2)" src="https://github.com/user-attachments/assets/f112f1ec-a66a-4d5d-96e8-040cde413d65" />

