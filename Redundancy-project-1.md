# Vyos1:
show interfaces
configure
set system host-name vyos1-nilesh
set interfaces ethernet eth0 description "To WAN"
set interfaces ethernet eth0 address 10.0.17.23/24
set interfaces ethernet eth1 description "To LAN"
set interfaces ethernet eth1 address 10.0.5.2/24

# Set default gateway and DNS server to SEC-350-Gateway Firewall (10.0.17.2), points WAN interface to the internet

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
show interfaces

# Nat rules

configure
set nat source rule 10 description "NAT FROM LAN to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade
commit
save
show nat source rule 10
#Configuring DNS forwarding
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding system
set service ssh listen address 0.0.0.0
commit
save
show service
ping google.com

# Vyos 2
show interfaces
configure
set system host-name vyos2-nilesh
set interfaces ethernet eth0 description "To WAN"
set interfaces ethernet eth0 address 10.0.17.83/24
set interfaces ethernet eth1 description "To LAN"
set interfaces ethernet eth1 address 10.0.5.3/24

# Set default gateway and DNS server to SEC-350-Gateway Firewall (10.0.17.2), points WAN interface to the internet

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
show interfaces

# Nat rules
'''
configure
set nat source rule 10 description "NAT FROM LAN to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade
commit
save
show nat source rule 10
'''
#Configuring DNS forwarding
'''
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding system
set service ssh listen address 0.0.0.0
commit
save
show service
ping google.com
'''
### Configure VRRP group on vyos1

```
configure
set high-availability vrrp group WAN vrid 163
set high-availability vrrp group WAN interface eth0
set high-availability vrrp group WAN priority '200'
set high-availability vrrp group WAN address 10.0.17.113/24

set high-availability vrrp group LAN vrid 20
set high-availability vrrp group LAN interface eth1
set high-availability vrrp group LAN priority '200'
set high-availability vrrp group LAN address 10.0.5.1/24

show high-availability vrrp
commit
save
```

### []Configure VRRP group on vyos2

```
configure
set high-availability vrrp group LAN vrid 20
set high-availability vrrp group LAN interface eth1
set high-availability vrrp group LAN priority '100'
set high-availability vrrp group LAN address 10.0.5.1/24

set high-availability vrrp group WAN vrid 163
set high-availability vrrp group WAN interface eth0
set high-availability vrrp group WAN priority '100'
set high-availability vrrp group WAN address 10.0.17.113/24

show high-availability vrrp
commit
save
```

# Web 01
To reset root password
Power on to web01, click e at the boot menu
After you press e from keyboard you would see a lot of text which may be clipped as per the size of your screen.
Search for the text rhgb quiet and replace it with init=/bin/bash.
Once done editing press ctrl+x and it will start booting with specified parameter. And you will get bash prompt.
Now check the status of root partition by running mount | grep root on the single user mode.
You may notice that root partition is reported to be 'ro' (Read Only). We need to have read-write permission on root partition to change the root password, to do so use the following command: mount -o remount,rw / then rerun the mount | grep root command to. ensure the changes were made
Screen Shot 2023-01-22 at 2 34 40 PM
Now you can change the root password by typing the passwd command. But that is not done. We need to relabel SELinux context. If we skip relabeling the whole SELinux context we would be able to login using using password. Type passwd root (your username), then enter. your new password twice. Then enter the following command # touch /.autorelabel
Reboot using the following command exec /sbin/init and login again to root account and see if everything works
Screen Shot 2023-01-22 at 2 38 25 PM
Configure web01 IP address:
log into web01
type nmtui
select edit a connection
Change IPv4 from automatic to manual
IP addr: 10.0.5.100/24
Gateway and DNS servers: 10.0.5.2
Screen Shot 2023-01-30 at 8 46 44 PM
Edit back to main menu of nmtui and select set system hostname, change hostname to web01-nilesh
Set up port forwarding, http to web01
Go back to vyos1
configure
show nat destination
set nat destination rule 10 description "HTTP->WEB01 on WAN"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 10.0.5.100
set nat destination rule 10 translation port 80
commit
save
show nat destination rule 10

set nat destination rule 20 description "SSH->WEB01 on WAN"
set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 10.0.5.100
set nat destination rule 20 translation port 22
show nat destination rule 20
Repeat for vyos2

Go back to web01 and ping 8.8.8.8. to test connection to internet

Screen Shot 2023-01-22 at 3 46 10 PM
Two-Factor Authentication
Do the following on web01 https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-8
To install epel repository and the Google Authenticator PAM module, Start a terminal session and type:
sudo yum search epel
sudo yum install epel-release
sudo yum install google-authenticator qrencode-libs
yum install google-authenticator
google-authenticator
You will be presented with a QR code, but the screen will cut it off. Instead open the Google Authenticator app, press the plus sign in the bottom right corner, click enter a set-up key, Account: root@localhost:localdomain, and then enter the key at the bottom of the QR code.
You will be first asked: Do you want authentication tokens to be time-based (y/n) y. Answer yes to that and you’ll be presented with a QR code. Scan that code with the Google Authenticator app, so you can add that account to your two-factor authentication app on your mobile device. You will also want to copy and save the emergency codes you are presented.
Next you will be asked: Do you want me to update your "~/.google_authenticator" file (y/n) y
Then you will be asked: Do you want to disallow multiple uses of the same authentication token? This restricts you to one login about every 30s, but it increases your chances to notice or even prevent man-in-the-middle attacks (y/n) y
After that you will be asked: By default, a new token is generated every 30 seconds by the mobile app. In order to compensate for possible time-skew between the client and the server, we allow an extra token before and after the current time. This allows for a time skew of up to 30 seconds between authentication server and client. If you experience problems with poor time synchronization, you can increase the window from its default size of 3 permitted codes (one previous code, the current code, the next code) to 17 permitted codes (the 8 previous codes, the current code, and the 8 next codes). This will permit for a time skew of up to 4 minutes between client and server. aptDo you want to do so? (y/n) n
Finally, you will be asked: If the computer that you are logging into isn't hardened against brute-force login attempts, you can enable rate-limiting for the authentication module. By default, this limits attackers to no more than 3 login attempts every 30s. Do you want to enable rate-limiting (y/n) y
Configuring OpenSSH to Use MFA/2FA
sudo cp /etc/pam.d/sshd /etc/pam.d/sshd.bak
sudo nano /etc/pam.d/sshd
add the following line to the end of the /etc/pam.d/sshd file
auth       required     pam_google_authenticator.so
Save and exit the file image
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo nano /etc/ssh/sshd_config
Change ChallengeResponseAuthentication from no to yes
Save and exit the file
sudo systemctl restart sshd.service
Go to xubuntu-lan and ssh into web01
ssh root@10.0.5.100

# Reflections
I really had fun setting all of these things up. This is the first time I got to set up MFA so this is definitely going to become a core memory. :)