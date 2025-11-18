Task 4 – Windows Firewall Rule Configuration

Objective
To understand how to manage Windows Firewall and practice creating, testing, and removing custom firewall rules.

Steps Completed
1. Opened *Windows Security* and navigated to:
   Firewall & Network Protection → Advanced Settings.
2. Viewed all existing *Inbound Rules* to understand what traffic is allowed or blocked.
3. Created a new inbound rule to *block TCP port 23 (Telnet)*:
   - Selected Rule Type: Port
   - Protocol: TCP
   - Specific Port: 23
   - Action: Block the connection
   - Profiles: Domain, Private, Public
   - Rule Name: Block_Telnet_Port_23
4. Enabled the Telnet client with:
   dism /online /Enable-Feature /FeatureName:TelnetClient
5. Tested the rule using:
   telnet <system-ip> 23
   The connection failed, showing that the firewall successfully blocked the port.
6. Removed the Telnet block rule after testing to return the firewall to its normal state.

Purpose of This Task
- To learn how Windows Firewall filters incoming network traffic.
- To understand why insecure ports like Telnet (23) should be blocked.
- To verify firewall rules by performing an actual connection test.
- To gain hands-on experience with basic network security.
