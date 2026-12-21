Microsoft Windows [Version 10.0.26300.10251]
(c) Microsoft Corporation. All rights reserved.

C:\Users\chowgani narendar\OneDrive\Desktop\CN lab\EX.1>ipconfig

Windows IP Configuration


Ethernet adapter vEthernet (WSL (Hyper-V firewall)):

   Connection-specific DNS Suffix  . :
   Link-local IPv6 Address . . . . . : fe80::1d14:6efe:af20:ec60%44
   IPv4 Address. . . . . . . . . . . : 172.21.144.1
   Subnet Mask . . . . . . . . . . . : 255.255.240.0
   Default Gateway . . . . . . . . . :

Wireless LAN adapter Wi-Fi 3:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

Wireless LAN adapter Wi-Fi 4:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . :
   IPv6 Address. . . . . . . . . . . : 2409:40f0:1030:17e9:a368:d428:773a:f071
   Temporary IPv6 Address. . . . . . : 2409:40f0:1030:17e9:48b5:a204:1b8:69d
   Link-local IPv6 Address . . . . . : fe80::efc7:a1fe:3275:5965%16
   IPv4 Address. . . . . . . . . . . : 10.209.7.108
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : fe80::3433:2fff:fe1a:4d3a%16
                                       10.209.7.253

C:\Users\chowgani narendar\OneDrive\Desktop\CN lab\EX.1>ipconfig /all

Windows IP Configuration

   Host Name . . . . . . . . . . . . : NG
   Primary Dns Suffix  . . . . . . . :
   Node Type . . . . . . . . . . . . : Mixed
   IP Routing Enabled. . . . . . . . : No
   WINS Proxy Enabled. . . . . . . . : No

Ethernet adapter vEthernet (WSL (Hyper-V firewall)):

   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Hyper-V Virtual Ethernet Adapter
   Physical Address. . . . . . . . . : 00-15-5D-40-11-2E
   DHCP Enabled. . . . . . . . . . . : No
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::1d14:6efe:af20:ec60%44(Preferred)
   IPv4 Address. . . . . . . . . . . : 172.21.144.1(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.240.0
   Default Gateway . . . . . . . . . :
   DHCPv6 IAID . . . . . . . . . . . : 738202973
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-30-85-6D-53-58-CD-C9-18-B9-AD
   NetBIOS over Tcpip. . . . . . . . : Enabled

Wireless LAN adapter Wi-Fi 3:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Realtek 8851BE Wireless LAN WiFi 6 PCI-E NIC #3
   Physical Address. . . . . . . . . : 5E-CD-C9-18-B9-AD
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes

Wireless LAN adapter Wi-Fi 4:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Realtek 8851BE Wireless LAN WiFi 6 PCI-E NIC #4
   Physical Address. . . . . . . . . : 5A-CD-C9-18-B9-AD
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes

Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Realtek 8851BE Wireless LAN WiFi 6 PCI-E NIC
   Physical Address. . . . . . . . . : 58-CD-C9-18-B9-AD
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   IPv6 Address. . . . . . . . . . . : 2409:40f0:1030:17e9:a368:d428:773a:f071(Preferred)
   Temporary IPv6 Address. . . . . . : 2409:40f0:1030:17e9:48b5:a204:1b8:69d(Preferred)
   Link-local IPv6 Address . . . . . : fe80::efc7:a1fe:3275:5965%16(Preferred)
   IPv4 Address. . . . . . . . . . . : 10.209.7.108(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : 19 December 2026 09:42:47 AM
   Lease Expires . . . . . . . . . . : 19 December 2026 11:12:56 AM
   Default Gateway . . . . . . . . . : fe80::3433:2fff:fe1a:4d3a%16
                                       10.209.7.253
   DHCP Server . . . . . . . . . . . : 10.209.7.253
   DHCPv6 IAID . . . . . . . . . . . : 257478089
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-30-85-6D-53-58-CD-C9-18-B9-AD
   DNS Servers . . . . . . . . . . . : 10.209.7.253
                                       2409:40f0:1030:17e9::77
   NetBIOS over Tcpip. . . . . . . . : Enabled

C:\Users\chowgani narendar\OneDrive\Desktop\CN lab\EX.1>ping 127.0.0.1

Pinging 127.0.0.1 with 32 bytes of data:
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128

Ping statistics for 127.0.0.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\Users\chowgani narendar\OneDrive\Desktop\CN lab\EX.1>ping 192.168.1.1

Pinging 192.168.1.1 with 32 bytes of data:
Request timed out.
Request timed out.
Request timed out.
Request timed out.

Ping statistics for 192.168.1.1:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),

C:\Users\chowgani narendar\OneDrive\Desktop\CN lab\EX.1>ping 8.8.8.8

Pinging 8.8.8.8 with 32 bytes of data:
Reply from 8.8.8.8: bytes=32 time=146ms TTL=113
Reply from 8.8.8.8: bytes=32 time=102ms TTL=113
Reply from 8.8.8.8: bytes=32 time=62ms TTL=113
Reply from 8.8.8.8: bytes=32 time=105ms TTL=113

Ping statistics for 8.8.8.8:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 62ms, Maximum = 146ms, Average = 103ms

C:\Users\chowgani narendar\OneDrive\Desktop\CN lab\EX.1>nslookup google.com
Server:  UnKnown
Address:  10.209.7.253

Non-authoritative answer:
Name:    google.com
Addresses:  2404:6800:4007:80f::200e
          192.179.20.139
          192.179.20.113
          192.179.20.102
          192.179.20.101
          192.179.20.100
          192.179.20.138


C:\Users\chowgani narendar\OneDrive\Desktop\CN lab\EX.1>tracert google.com

Tracing route to google.com [2404:6800:4007:80f::200e]
over a maximum of 30 hops:

  1    75 ms     5 ms    93 ms  2409:40f0:1030:17e9::77
  2     *        *        *     Request timed out.
  3   112 ms    62 ms   135 ms  2405:200:521a:31:3925::1
  4     *        *        *     Request timed out.
  5     *        *        *     Request timed out.
  6   101 ms   100 ms    98 ms  2405:200:801:700::d5a
  7     *        *        *     Request timed out.
  8     *        *        *     Request timed out.
  9    69 ms   113 ms   100 ms  2001:4860:1:1::170
 10   113 ms    89 ms   100 ms  2001:4860:1:1::170
 11   121 ms    76 ms   100 ms  lcmaaa-au-in-x0e.1e100.net [2404:6800:4007:80f::200e]

Trace complete.

C:\Users\chowgani narendar\OneDrive\Desktop\CN lab\EX.1>getmac

Physical Address    Transport Name                              
=================== ==========================================================
58-CD-C9-18-B9-AD   \Device\Tcpip_{AD0FB226-C33C-48CB-AC85-FC350CC3C861}

C:\Users\chowgani narendar\OneDrive\Desktop\CN lab\EX.1>