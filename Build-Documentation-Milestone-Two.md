DHCP1-


DHCP2-


MGMT2-
MGMT2 will serve as the controller for ansible and also will be able to control parts of the domain. Configure the networking aspect properly by creating and editing the 01-netcfg.yaml file, which will include the IP address, default gateway, subnet mask, and DNS server. Ours are 172.16.1.16, 172.16.1.2, /24, and 172.16.1.12 respectively. Once you can network and DHCP1 and 2 are setup and can run an nslookup of the DNS, configure the RSA keys so you can control DHCP 1 and 2. First create a sudo deployer user and add it to the sudoers group. Make sure all passwords for deployer are the same. Ours is Ch@mpl@1n!20. Run these commands in order (sudo apt-add-repository ppa:ansible/ansible, sudo apt-get update, sudo apt-get install sshpass ansible -y, sudo apt-get install python, pip python-setuptools -y, sudo pip install wheel pywinrm pywinrm[kerberos]) to set up andisble, and then make sure ansible is correctly set up with ansible --version. Next, create the RSA keypair with a protected passphrase (we left the passphrase blank). Use ssh-keygen to create a key, then add it to your home files. Next, copy it to DHCP1 and 2 through an ssh connection with ssh-copy-id in mgmt2. In the SSH connection, add the key to each VM 

Util-
