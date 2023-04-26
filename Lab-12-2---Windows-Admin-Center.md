# Lab 12-2 - Windows Admin Center

## Pre-Lab Configuration:

You have some new systems - please do the following:

### AD01

1. Make sure system is on your LAN Network
2. Before configuring Networking, use sconfig to turn updates to Manual
3. Set Timezone to be EST
4. Set the Hostname to be AD01
5. IP is 10.0.5.5/24
6. Install AD/DS, providing a domain of yourname.local
7. DHCP is a good idea (On your LAN only), you can either integrate that within AD or on one of your linux lan systems
8. Create a named Domain Admin and a named Domain User

### FS01

1. Make sure system is on your LAN Network
2. Before configuring Networking, use sconfig to turn updates to Manual
3. Set Timezone to be EST
4. Set the Hostname to be FS01
5. IP Address is 10.0.5.7
6. Joined to yourname.local

### WKS1

1. Make sure system is on your LAN Network
2. Joined to your domain
3. DHCP is a nice touch but not required

## LAB - Windows Admin Center

### Deliverable 2

Figure out how to add functionality to WAC that will allow us to manage AD and DNS.

1. Open the Windows Admin Center on FS01.
2. Click on "Add Connection" in the Connections tab.
3. Select "Active Directory" from the list of extensions.
4. Install the extension and add your AD01 domain controller to the list of connections.
5. Repeat the above steps for the DNS extension.

### Deliverable 3

Figure out how to invoke a remote PowerShell session with AD01.

1. Open the Windows Admin Center on FS01.
2. Click on "PowerShell" in the Tools tab.
3. Type the following command: `Enter-PSSession -ComputerName AD01`

### Deliverable 4

Figure out how to deal with this error for wks1 and demonstrate your success by using the Remote Desktop Feature within WAC.

The error message might be related to Remote Desktop Protocol (RDP) settings on the target machine. To resolve the issue:

1. Open the Windows Admin Center on WKS1.
2. Go to the "Settings" tab and select "Remote Desktop".
3. Make sure that the "Enable Remote Desktop" option is turned on.
4. Click on "Apply".

After enabling Remote Desktop on WKS1, you can connect to it via the Remote Desktop feature in Windows Admin Center.

### Deliverable 5

Tech Journal. Provide a link to the technical documentation required to complete this lab.

The technical documentation for this lab can be found on Microsoft Docs:

* [Windows Admin Center documentation](https://docs.microsoft.com/en-us/windows-server/manage/windows-admin-center/overview)

Reflection:

Windows Admin Center provides a modern and convenient way to manage Windows servers and services. It allows administrators to remotely manage multiple servers and services from a single console, without having to switch between different tools and interfaces. Windows Admin Center also provides a secure and customizable experience, with role-based access control and support for third-party extensions. Overall, Windows Admin