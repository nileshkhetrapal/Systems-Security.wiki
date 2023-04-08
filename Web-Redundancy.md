Title: Web and Proxy Redundancy Setup Documentation

Objective: Set up web and proxy redundancy

## Task 1: Set up web02

Type: Setup
Stack:

* Apache
  Entities:
* web02

Steps:

1. Install Apache on web02:
  a. Update package lists: `sudo apt-get update` b. Install Apache: `sudo apt-get install apache2`
  
2. Create http pages for web01 and web02 that show their hostnames:
  a. Create an index.html file: `sudo nano /var/www/html/index.html` b. Add content to the file: `<h1>Welcome to [hostname]</h1>` c. Replace `[hostname]` with the respective hostname (web01 or web02)
  d. Save and exit the file.
  
3. Configure network settings:
  a. Configure IP addresses, subnet masks, and gateways as required for web02.
  b. Restart the network service: `sudo systemctl restart networking`

* Install Apache on web02:
  
  `sudo apt-get update
  sudo apt-get install apache2`
  
* Create http pages for web01 and web02 that show their hostnames:
  
  `sudo nano /var/www/html/index.html`
  
  Add the following content to the file, replacing `[hostname]` with the respective hostname (web01 or web02):
  
  `<h1>Welcome to [hostname]</h1>`
  
  Save and exit the file.
  
* Configure network settings:
  
  Configure IP addresses, subnet masks, and gateways as required for web02. This can be done using the appropriate network configuration commands for your system.
  
  Restart the network service:
  
  
  `sudo systemctl restart networking`
  

## Task 2: Configure VRRP

Type: Setup
Stack:

* VyOS
  Entities:
* vyos1
* vyos2

Steps:

1. Put vyos1 and vyos2 on the OPT network:
  a. Configure appropriate interfaces and IP addresses for both devices.
  
2. Configure VRRP for OPT:
  a. Set up VRRP on vyos1 and vyos2 with appropriate virtual IP and priorities.
  b. Enable VRRP on both devices.

1. Configure interfaces and IP addresses on both devices:

`configure
set interfaces ethernet eth0 address 10.0.0.1/24
set interfaces ethernet eth1 address 192.168.10.1/24
commit
save
exit`

Note: Replace the interface names and IP addresses with the appropriate values for your network.

2. Enable VRRP on both devices:

`configure
set interfaces ethernet eth1 vrrp vrrp-group 1 virtual-address 192.168.10.10
set interfaces ethernet eth1 vrrp vrrp-group 1 priority 200
set interfaces ethernet eth1 vrrp vrrp-group 1 preempt true
commit
save
exit`

Note: Replace the virtual IP address and priority values with the appropriate values for your network. You may also need to configure additional VRRP groups for different interfaces or IP addresses.

Repeat the above steps on both vyos1 and vyos2 devices.
  

## Task 3: Set up keepalived between ha1 and ha2

Type: Setup
Stack:

* HAProxy
* Keepalived
  Entities:
* ha1
* ha2

Steps:

1. Configure HAProxy:
  a. Install HAProxy on ha1 and ha2: `sudo apt-get install haproxy` b. Configure load balancing and backend server settings for HAProxy.
  
2. Configure Keepalived:
  a. Install Keepalived on ha1 and ha2: `sudo apt-get install keepalived` b. Configure Keepalived settings for VRRP and health checks.
  c. Start Keepalived service: `sudo systemctl start keepalived`
  
3. Set up VRRP on HA proxies:
  a. Configure VRRP on ha1 and ha2 with appropriate virtual IP and priorities.
  
4. Change port forwarding to HA proxy:
  a. Update port forwarding rules on the router/firewall to point to the HAProxy virtual IP.

Task 3: Set up keepalived between ha1 and ha2

1. Configure HAProxy:

a. Install HAProxy on ha1 and ha2:

`sudo apt-get update
sudo apt-get install haproxy`

b. Configure load balancing and backend server settings for HAProxy:

`sudo nano /etc/haproxy/haproxy.cfg`

Add the following configuration:

`frontend web
 bind <HAProxy Virtual IP>:80
 mode http
 default_backend web-backend
backend web-backend
 mode http
 balance roundrobin
 server web01 <web01 IP>:80 check
 server web02 <web02 IP>:80 check`

Save and exit the file.

2. Configure Keepalived:

a. Install Keepalived on ha1 and ha2:

`sudo apt-get update
sudo apt-get install keepalived`

b. Configure Keepalived settings for VRRP and health checks:

`sudo nano /etc/keepalived/keepalived.conf`

Add the following configuration:

`global_defs {
 router_id <ha1 or ha2 hostname>
}
vrrp_script chk_haproxy {
 script "/usr/bin/killall -0 haproxy"
 interval 2
 weight 2
}
vrrp_instance VI_1 {
 interface <network interface>
 state MASTER
 virtual_router_id 51
 priority 101
 authentication {
 auth_type PASS
 auth_pass <password>
 }
 virtual_ipaddress {
 <HAProxy Virtual IP>
 }
 track_script {
 chk_haproxy
 }
}`

Replace `<ha1 or ha2 hostname>` with the respective hostname, `<network interface>` with the network interface used for VRRP, `<password>` with a strong authentication password, and `<HAProxy Virtual IP>` with the virtual IP used for HAProxy.

c. Start Keepalived service:

`sudo systemctl start keepalived`

3. Set up VRRP on HA proxies:

a. Configure VRRP on ha1 and ha2 with appropriate virtual IP and priorities:

`sudo nano /etc/network/interfaces`

Add the following configuration:

`auto <network interface>
iface <network interface> inet static
 address <HAProxy Virtual IP>
 netmask <subnet mask>
 vrrp_instance VI_1 {
 interface <network interface>
 state MASTER|BACKUP
 virtual_router_id 51
 priority 101|100
 authentication {
 auth_type PASS
 auth_pass <password>
 }
 virtual_ipaddress {
 <HAProxy Virtual IP>
 }
 }`

Replace `<network interface>` with the network interface used for VRRP, `<HAProxy Virtual IP>` with the virtual IP used for HAProxy, `<subnet mask>` with the subnet mask used for the network, `<password>` with a strong authentication password, and `<state>` and `<priority>` with the appropriate values for each server (ha1 should be MASTER with higher priority, while ha2 should be BACKUP with lower priority).

4. Change port forwarding to HA proxy:

a. Update port forwarding rules on the router/firewall to point to the HAProxy virtual IP. This will depend on the specific router/firewall being used, but the general steps are:

* Log in to the router/firewall management interface.
* Navigate to the port forwarding or NAT settings.
* Add a new rule to forward traffic on port 80 (and any other relevant ports) to the HAProxy virtual IP.

## Task 4: Demo video commands

Type: Demo
Stack:

* cURL
* SSH
  Entities:
* xubuntu-wan
* xubuntu-lan
* vyos1
* vyos2
* ha1
* ha2
* web01
* web02

Steps:

1. Bring down vyos1:
  a. Log in to vyos1 and disable the VRRP interface.
  
2. Bring down ha1:
  a. Log in to ha1 and stop the Keepalived service: `sudo systemctl stop keepalived`
  
3. Check the status of VRRP and servers:
  a. Verify the status of VRRP on vyos2 and ha2.
  b. Use cURL to check the http pages for web01 and web02, ensuring proper load balancing and failover.

# Setting up the Web Servers and High Availability Environment"
Introduction:
This document provides step-by-step instructions for setting up the web servers, vyos routers, and high availability environment. The goal is to configure two web servers (web01 and web02), two VyOS routers (vyos1 and vyos2), and two HA proxies (ha1 and ha2) to ensure reliable and high-availability services.
Step 1: Setting up web02
1.1. Install Apache on web02. Apache is an open-source web server software that can be used to host dynamic and static web pages. To install Apache, run the following command in the terminal:
sql
```
Copy code
sudo apt-get update
sudo apt-get install apache2
```
1.2. Verify the Apache installation by visiting the IP address of web02 in a web browser. If Apache is installed correctly, a default page should appear that says "Apache2 Ubuntu Default Page".
Step 2: Creating HTTP pages
2.1. On both web01 and web02, create an HTML file that displays the hostname of the server. To create this file, open a text editor and paste the following code:
php
```
Copy code
<html>
<head>
  <title>Web Server Hostname</title>
</head>
<body>
  <h1>This is Web Server: <em><?php echo gethostname(); ?><_em><_h1>
</body>
</html>
```
2.2. Save this file as "index.html" in the Apache default root directory, which is usually located at "_var_www/html".
Step 3: Configuring VyOS Routers
3.1. Put vyos1 and vyos2 on the OPT network. The OPT network is used to connect the web servers and HA proxies to the Internet. To configure the VyOS routers, connect to each router using the VyOS CLI and run the following commands:
sql
```
Copy code
set interfaces ethernet eth0 address 'IP_ADDRESS/NETMASK'
set interfaces ethernet eth0 description 'OPT Network'
commit
```
Replace 'IP_ADDRESS/NETMASK' with the appropriate IP address and netmask for the OPT network.
3.2. Add the OPT setting to vyos. To do this, run the following command in the VyOS CLI:
sql

Copy code
```
set protocols static route 0.0.0.0/0 next-hop 'GATEWAY_IP'
commit
```
Replace 'GATEWAY_IP' with the IP address of the default gateway for the OPT network.
Step 4: Configuring High Availability Proxies
4.1. Put ha1 and ha2 on the OPT network. Follow the same steps as in Step 3 to configure the IP address and netmask for the OPT network.
4.2. Set the hostname and IP addresses on ha1 and ha2. To set the hostname, run the following command in the terminal:
python
```
Copy code
sudo hostnamectl set-hostname 'HOSTNAME'
Replace 'HOSTNAME' with the desired hostname for the HA proxy. To set the IP address, follow the same steps as in Step 3.
```
4.3. Set up keepalived between ha1 and ha2. Keepalived is a free and open-source high-availability solution that can be used to monitor the health of HA proxies and automatically failover traffic to the healthy proxy. To set up keepalived, follow these steps:
4.3.1. Install keepalived on both ha1 and ha2. To install keepalived, run the following command in the terminal:
sql
```
Copy code
sudo apt-get update
sudo apt-get install keepalived
```
4.3.2. Configure the keepalived virtual IP address. The virtual IP address is the IP address that the HA proxies will share. To configure the virtual IP address, create a keepalived configuration file on both ha1 and ha2 and paste the following code:
```
vrrp_instance VI_1 {
    state MASTER
    interface eth0
    virtual_router_id 51
    priority 100
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass mypassword
    }
    virtual_ipaddress {
        VIP_ADDRESS/NETMASK
    }
}
```
Replace 'VIP_ADDRESS/NETMASK' with the desired virtual IP address and netmask.
4.3.3. Save the keepalived configuration file in the appropriate location, usually "_etc_keepalived/keepalived.conf".
4.3.4. Start the keepalived service on both ha1 and ha2. To start the keepalived service, run the following command in the terminal:
sql
```
Copy code
sudo service keepalived start
```
Step 5: Changing the IP of Port Forwarding to HA Proxy
5.1. The port forwarding rule should be changed to forward traffic to the virtual IP address of the HA proxies, instead of directly to the web servers. To change the port forwarding rule, follow the steps specific to your router or firewall device.
Step 6: Configuring VRRP for the OPT Network
6.1. VRRP (Virtual Router Redundancy Protocol) is used to ensure high-availability of the default gateway on the OPT network. To configure VRRP, follow the specific steps for your router or firewall device.
Conclusion:
This document has provided detailed instructions for setting up a high-availability environment for web servers and HA proxies. By following these steps, you can ensure reliable and high-availability services for your users. However, as every network is unique, these instructions may need to be modified to fit the specific requirements of your environment.

