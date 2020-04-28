
w1-
Automatically logged in upon startup. Make your way to IPv4 properties. Enter IP address, Subnet mask, Default gateway, and DNS server. Ours were 172.16.1.100, 255.255.255.0, 172.16.1.2, 172.16.1.12 respectively. 
Afterwards, make your way to your pfsense firewall webpage via the LAN IP address of the firewall. Set it up, and then you will be connected to the internet. Join the domain, FINAL or final.local with w1 once it is setup.

w2-
Automatically logged in upon startup. Make your way to IPv4 properties. Enter IP address, Subnet mask, Default gateway, and DNS server. Ours were 172.16.1.150, 255.255.255.0, 172.16.1.2, 172.16.1.12 respectively. Join the domain, FINAL or final.local with w2 once it is set up.

dc1- 
dc1 will serve as the VM to install AD services for Server Core. Use sconfig to network properly IP address, Subnet mask, Default gateway, and DNS server. 172.16.1.12, 255.255.255.0, 172.16.1.2, 172.16.1.12 respectively. Install the commands for a new forest using powershell through elevation.


dc2-
Use sconfig to network properly IP address, Subnet mask, Default gateway, and DNS server. Ours are 172.16.1.13, 255.255.255.0, 172.16.1.2, 172.16.1.12 respectively.

