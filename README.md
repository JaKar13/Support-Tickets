# Support Tickets- Using realistic scenarios for demonstration

Ticket 001 – No Internet AccessTicket ID: INC-2026-001

Priority: High

Category: Network / Connectivity

Reported by: User (Sales)

Device: Windows 11

User Report:
“I have no internet. The network icon shows a globe with a warning. I can’t open any websites or Teams.”

Troubleshooting Steps Performed:
1. Verified physical/virtual network adapter is connected in VMware.

2. Ran Get-NetAdapter → Status showed “Up”.

3. Checked IP configuration: Get-NetIPConfiguration → Received APIPA address (192.168.x.x).

4. Tested connectivity: Test-Connection 8.8.8.8 → Failed(Simulated).

5. Checked DNS: Get-DnsClientServerAddress.

6. Released/renewed IP and flushed DNS.

Resolved 
<img width="999" height="543" alt="Screenshot 2026-12-03 115446" src="https://github.com/user-attachments/assets/efaf03c5-b65b-47db-a19d-9bdf4d992a16" />
<img width="817" height="183" alt="Screenshot 2026-12-03 115752" src="https://github.com/user-attachments/assets/a7aca56e-6ca9-4d5b-86c4-e0ee5d29e000" />


Root Cause:
DHCP failed. The VM network adapter was set to NAT but the guest had a corrupted network stack / stale configuration after a previous snapshot restore.

