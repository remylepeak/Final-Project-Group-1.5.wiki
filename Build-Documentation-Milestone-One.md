The build documentation for each server used in week 1. We used the following Vms, which are listed below:

fw1-
Configure both the LAN and WAN with your respective IP addresses, Subnet mask, Default gateway, and DNS server. The
WAN IP is 10.0.17.15/24, the LAN IP is 172.16.1.2/24. Configure the rest of the settings as normal

w1-
Automatically logged in upon startup. Make your way to IPv4 properties. Enter IP address, Subnet mask, Default gateway, and DNS server. Ours were 172.16.1.100, 255.255.255.0, 172.16.1.2, 172.16.1.12 respectively. 
Afterwards, make your way to your pfsense firewall webpage via the LAN IP address of the firewall. Set it up, and then you will be connected to the internet. Join the domain, FINAL or final.local with w1 once it is setup.

w2-
Automatically logged in upon startup. Make your way to IPv4 properties. Enter IP address, Subnet mask, Default gateway, and DNS server. Ours were 172.16.1.150, 255.255.255.0, 172.16.1.2, 172.16.1.12 respectively. Join the domain, FINAL or final.local with w2 once it is set up.

dc1- 
dc1 will serve as the VM to install AD services for Server Core. Use sconfig to network properly IP address, Subnet mask, Default gateway, and DNS server. 172.16.1.12, 255.255.255.0, 172.16.1.2, 172.16.1.12 respectively. Install the commands for a new forest using powershell through elevation.


dc2-
Use sconfig to network properly IP address, Subnet mask, Default gateway, and DNS server. Ours are 172.16.1.13, 255.255.255.0, 172.16.1.2, 172.16.1.12 respectively.

mgmt1- 
Mgmt1 will use server core to manage the network. Configure IP address, Subnet mask, Default gateway, and DNS server. Ours are 172.16.1.14, 255.255.255.0, 172.16.1.2, 172.16.1.12. Give it a hostname and reboot, then log in with the domain user. Install the Remote Server Administration Tools, including Role Administration Tools, DCHP and DNS Server Tools, and File Services Tools in  server manager. You should be able to create new Domain users, and add one to the Domain Admin Users group. Create AAA and PTR records for all of the hosts you have configured so far. 

Redundant ADDS-
Add the Role Failover Clustering through Server Manager. Add the two VMS, DC1 and DC2 to use to make the redundancy work. Configure the rest, then it will be set up. 

