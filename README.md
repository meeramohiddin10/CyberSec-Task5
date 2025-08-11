Task-5:
Wireshark Packet Capture Report
--------------------------------
1. Objective
------------
The purpose of this activity was to perform a network packet capture using Wireshark, filter specific protocols, and analyze captured packets to understand communication details between devices.

2. Tools Used
--------------
Wireshark v4.4.8 

3. Steps Performed
------------------
Step 1 – Opening Wireshark
--------------------------
Launched Wireshark and navigated to the main capture interface.

Screenshot: wireshark_open.png

Step 2 – Selecting Network Interface
------------------------------------
Selected the Wi-Fi interface as the active capture interface.

Verified that the correct adapter was chosen for monitoring traffic.

Step 3 – Starting Capture
--------------------------
Clicked the blue shark fin icon to start capturing live traffic.

Allowed the capture to run for approximately 1 minute to collect enough packets.

Screenshot: capture_done.png

Step 4 – Applying Filters
-------------------------
DNS Filter:
-----------
Used display filter: dns

Observed multiple DNS queries and responses for various domains (e.g., microsoft.com, office.com).

Screenshot: filter_dns.png

TCP Filter:
-----------
Used display filter: tcp

Observed TCP handshakes, acknowledgments, and data transfer segments.

Screenshot: filter_tcp.png

Step 5 – Analyzing a Specific Packet
Selected a TCP packet for detailed inspection.

Packet breakdown showed:

Ethernet II: MAC addresses of source and destination.

IPv4 Header: Source IP 192.168.29.20, Destination IP 192.168.29.149.

TCP Layer: Source port 52678, Destination port 8009.

Screenshot: packet_details.png

4. Observations
---------------
DNS Traffic: The capture contained multiple DNS lookups, indicating active name resolution during browsing or application usage.

TCP Communication: Evidence of TCP three-way handshake (SYN, SYN-ACK, ACK) and ongoing data transfer.

Protocol Diversity: The capture included both IPv4 and IPv6 traffic.

Local Network Activity: The local private IP range 192.168.29.x was actively communicating with other devices and external servers.

5. Conclusion
-------------
Select the correct network interface for capturing live traffic.

Use Wireshark filters to isolate specific protocols like DNS and TCP.

Interpret packet structure across Ethernet, IP, and TCP/UDP layers.

Gain insights into network communication patterns in real time.