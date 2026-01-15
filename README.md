WIRESHARK ICMP CAPTURE

Objective
Capture and verify ICMP Echo Request and Echo Reply packets using Wireshark in Kali Linux.

Environment
• OS: Kali Linux
• Tool: Wireshark
• Network Interface: Active interface with LAN/Internet access

Targets and IP Addresses
• Google: 10.0.3.15
• Gateway: 192.168.0.105
• Localhost: 127.0.0.1
• Windows XP VM: 192.168.56.104

Steps Performed
1. Opened Wireshark and started capture on the active network interface.
2. Ran exactly 4 pings to each target one at a time:
3. ping -c 4 <IP_address>
4. Applied the display filter : icmp
5. Verified 4 ICMP Echo Requests and 4 ICMP Echo Replies for each target.
6. Saved each capture in pcapng format.

Capture Files :
    - Google.pcapng
    - Gateway.pcapng
    - localhost.pcapng
    - Windows_XP.pcapng
Each file contains exactly 8 ICMP packets (4 requests + 4 replies).



