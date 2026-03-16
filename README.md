# Office_Network


Office Network Setup and Configuration (Step-by-Step)
1. Network Planning (Design Phase)

Before configuration, we design the network structure.

Network Topology
Internet
   │
   │
Router
   │
   │
Switch
 ├──────── PC1
 ├──────── PC2
 ├──────── Printer
 └──────── Laptop
IP Address Plan
Device	IP Address	Subnet Mask
Router	192.168.1.1	255.255.255.0
PC1	DHCP	255.255.255.0
PC2	DHCP	255.255.255.0
Printer	192.168.1.10	255.255.255.0
2. Hardware Setup
Devices Used

Router

Network Switch

LAN Cables (Ethernet)

Computers / Laptops

Printer

Physical Connection Steps

Connect Internet cable to Router WAN port

Connect Router LAN port to Switch

Connect PCs and printer to switch using LAN cables

Internet → Router → Switch → Devices
3. Router Configuration

Login to router via browser.

192.168.1.1
Login Credentials
Username: admin
Password: admin
Step 1: Configure LAN IP

Set router LAN IP.

Example:

IP Address: 192.168.1.1
Subnet Mask: 255.255.255.0

This becomes Default Gateway for all devices.

Step 2: Configure DHCP Server

DHCP automatically assigns IP addresses.

Enable DHCP.

Example configuration:

DHCP Server: Enabled

Start IP: 192.168.1.100
End IP: 192.168.1.200

Subnet Mask: 255.255.255.0
Default Gateway: 192.168.1.1
DNS Server: 8.8.8.8

Now devices automatically get IP addresses.

4. DNS Configuration

DNS converts domain name → IP address.

Example:

google.com → 142.250.183.78
DNS Setup

Configure in router:

Primary DNS: 8.8.8.8
Secondary DNS: 8.8.4.4

Or use ISP DNS.

5. Switch Configuration

Basic switches usually do not require configuration.

Steps:

Connect router to switch

Connect devices to switch

Check link lights

Managed switch configuration example:

enable
configure terminal
hostname OfficeSwitch
interface vlan 1
ip address 192.168.1.2 255.255.255.0
no shutdown
6. Client Device Configuration

On Windows PC:

Step 1

Go to:

Control Panel
Network and Sharing Center
Change Adapter Settings
Step 2

Open Ethernet Properties

Select

Internet Protocol Version 4 (IPv4)

Set:

Obtain IP automatically
Obtain DNS automatically

DHCP will assign IP.

Step 3: Verify IP Address

Open Command Prompt.

Run:

ipconfig

Example output:

IP Address: 192.168.1.105
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.1.1
7. Network Testing
Test 1: Ping Router
ping 192.168.1.1

Result:

Reply from 192.168.1.1

Network working.

Test 2: Ping Another PC
ping 192.168.1.106

Confirms LAN communication.

Test 3: Internet Test
ping google.com

If successful → DNS working.

Test 4: Traceroute

Shows path packets take.

tracert google.com

Example:

Router → ISP → Internet → Google Server
8. Troubleshooting

Common issues and solutions.

Problem	Solution
No IP address	Check DHCP
No internet	Check gateway
DNS not working	Check DNS server
Device not detected	Check cable or switch port

Useful commands:

ipconfig
ping
tracert
nslookup
9. Security Configuration

Basic network security steps.

• Change router default password
• Enable firewall
• Disable unused ports
• Enable WPA2/WPA3 WiFi security

10. Final Result

After configuration:

✔ All devices connected to network
✔ IP assigned automatically via DHCP
✔ DNS resolving domain names
✔ Internet working
✔ Network connectivity tested using ping & traceroute
