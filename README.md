Small-Office LAN, Wireless & DHCP Network Simulation


Project Overview

Designed, configured, and troubleshot a simulated small-office local area network (LAN) in Cisco Packet Tracer. The network provides centralized dynamic IP addressing via a router-based DHCP server, wired desktop connectivity, and secure wireless access for mobile endpoints.

Network Architecture & Devices

• Router (Cisco 2911): Configured as the default gateway (192.168.10.1/24) and central DHCP server.
• Switch (Cisco 2960-24TT): Connects wired workstations, the gateway router, and the wireless access point.
• Wireless Router (WRT300N): Configured as a wireless access point (bridged via LAN port with local DHCP disabled to prevent IP conflicts).
• End Devices: 3 wired desktop PCs and 1 wireless laptop (WPC300N module).

Key Configurations Implemented

• Router Gateway & DHCP Pool:
	• Assigned static IP 192.168.10.1/24 to GigabitEthernet0/0.
	• Excluded reserved infrastructure IPs (192.168.10.1 – 192.168.10.10).
	• Configured DHCP pool OFFICE_LAN (192.168.10.0/24) with default gateway 192.168.10.1 and DNS 8.8.8.8.
• Wireless Security:
	• Configured SSID Office_WiFi secured with WPA2-Personal (AES) authentication.
	• Disabled internal DHCP on the WRT300N so all wireless clients receive IPs from the main router.

Verification & Troubleshooting

• DHCP Lease Verification: Confirmed active IP leases (192.168.10.11 – 192.168.10.14) across all wired and wireless clients using show ip dhcp binding.
• End-to-End Connectivity: Verified 0% packet loss using ICMP ping tests from the wireless laptop to the router gateway and wired workstations.
• Issues Resolved: Diagnosed an initial ping timeout caused by dynamic DHCP lease ordering and ARP broadcast resolution; verified exact client IP allocations and confirmed full Layer 2/Layer 3 reachability.

Repository Contents

• Small_Office_LAN_DHCP_WiFi.pkt — Complete Cisco Packet Tracer project file.
• /screenshots — Network topology, router DHCP binding table, and successful ping verification.
