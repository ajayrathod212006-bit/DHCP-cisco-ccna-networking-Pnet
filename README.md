# DHCP-cisco-ccna-networking-Pnet
Lab demonstrating DHCP server configuration on a Cisco C3725 router assigning IP addresses dynamically to VPCS clients through an L2 switch.

Nodes (5): 1 Router (192.168.10.1), 1 L2 Switch (R2), 3 VPCS (DHCP_IP - 192.168.10.2, .3, .4)

Connections:
192.168.10.1 (fa0/0) ↔ R2 (e0/3)
R2 (e0/0) ↔ DHCP_IP - 192.168.10.2 (eth0)
R2 (e0/1) ↔ DHCP_IP - 192.168.10.3 (eth0)
R2 (e0/2) ↔ DHCP_IP - 192.168.10.4 (eth0)

IP Labels / Naming: Gateway 192.168.10.1, DHCP clients 192.168.10.2–.4
