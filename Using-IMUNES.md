Jump to:
 - [Ping](#ping)
 - [Traceroute](#traceroute)
 - [RIP](#rip)
 - [OSPF](#ospf)
 - [DHCP](#dhcp)
 - [DNS, Mail and WEB](#dns-mail-and-web)
 - [IPsec](#ipsec)

## Ping
Open the topology `imunes-examples/Ping/ping.imn` and you should see this:

![](http://imunes.net/images/ping_topology.png)

_Execute_ the experiment, right click on the _pc1_ node and use _Wireshark_ to capture traffic on the _eth0_ interface.

Double click on the _pc1_ node to open the console shell and execute:
```console
root@pc1:/ # ping 10.0.8.10
```

to ping the _server_ node.

After a few pings, terminate it by pressing `Ctrl+C` on your keyboard. The output of the ping command should be something like this:

```console
root@pc1:/ # ping 10.0.8.10
PING 10.0.8.10 (10.0.8.10): 56 data bytes
64 bytes from 10.0.8.10: icmp_seq=0 ttl=59 time=23.202 ms
64 bytes from 10.0.8.10: icmp_seq=1 ttl=59 time=16.003 ms
64 bytes from 10.0.8.10: icmp_seq=2 ttl=59 time=15.834 ms
^C
--- 10.0.8.10 ping statistics ---
3 packets transmitted, 3 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 15.834/18.346/23.202/3.434 ms
```

After doing this, the _Wireshark_ window should display some captured packets:

![](http://imunes.net/images/ping_wireshark.png)

Packets 1 and 2 are ARP used by _pc1_ to find out the MAC address of its gateway router. After _pc1_ receives the address, it starts sending ICMP packets. While it's sending them, _Wireshark_ should be able to 'see' the packets being sent (_ping request_) and received (_ping reply_) and that means the _server_ node is available.

## Traceroute
Open the topology `imunes-examples/Traceroute/traceroute.imn` and you should see this:

![](http://imunes.net/images/traceroute_topology.png)

_Execute_ the experiment, right click on the _pc1_ node and use _Wireshark_ to capture traffic on the _eth0_ interface.

Double click on the _pc1_ node to open the console shell and execute:

```console
root@pc1:/ # traceroute 10.0.8.10
```

to check the route to _server_ node.

The output should be:

```console
root@pc1:/ # traceroute 10.0.8.10
traceroute to 10.0.8.10 (10.0.8.10), 64 hops max, 52 byte packets
 1  10.0.0.1 (10.0.0.1)  3.618 ms  3.929 ms  3.978 ms
 2  10.0.1.1 (10.0.1.1)  5.965 ms  5.536 ms  5.976 ms
 3  10.0.2.2 (10.0.2.2)  7.969 ms  7.530 ms  7.979 ms
 4  10.0.3.1 (10.0.3.1)  9.969 ms  9.524 ms  9.980 ms
 5  10.0.7.2 (10.0.7.2)  11.969 ms  11.524 ms  11.984 ms
 6  10.0.8.10 (10.0.8.10)  15.968 ms  15.502 ms  15.972 ms
```

_Wireshark_ should show a lot of captured packages:

![](http://imunes.net/images/traceroute_wireshark.png)

First, _pc1_ sends 3 UDP packets with TTL (time-to-live) of 1 so when the next node in the network recieves it, it lowers its TTL for 1 (to 0) and sends an ICMP error message _Time-to-live exceeded_ back to node _pc1_.

Because the ICMP header contains the nodes source IP address, node _pc1_ now knows the IP address of the first destination node. The next 3 UDP packets have TTL 2, so they will reach one node more than the previous batch. It keeps incrementing TTL and sending packets until the packets reach their final destination.

If you'd run traceroute from the _server_ node, the output would be:

```console
root@server:/ # traceroute 10.0.0.21
traceroute to 10.0.0.21 (10.0.0.21), 64 hops max, 52 byte packets
 1  10.0.8.1 (10.0.8.1)  7.366 ms  3.788 ms  3.977 ms
 2  10.0.7.1 (10.0.7.1)  7.959 ms  5.501 ms  5.965 ms
 3  10.0.3.2 (10.0.3.2)  9.968 ms  7.462 ms  7.979 ms
 4  10.0.2.1 (10.0.2.1)  11.970 ms  9.509 ms  9.971 ms
 5  10.0.1.2 (10.0.1.2)  13.974 ms  11.475 ms  11.978 ms
 6  10.0.0.21 (10.0.0.21)  19.975 ms  15.478 ms  15.973 ms
```

Notice the different step values are actually the same routers but different interfaces, and the routes from _pc1_ and _server_ nodes are the same. Sometimes, this isn't the case (when routers configure their routes differently in different directions).

## RIP

Open the topology `imunes-examples/RIP/RIP.imn` and you should see this:

![](http://imunes.net/images/rip_topology.png)

_Execute_ the experiment, right click on the _router3_ node and use _Wireshark_ to capture traffic on the _eth3_ interface.
You will see _Request RIPv2_ packets and their _Response_ packets.

_Response_ packet has the list of all the IP addresses and their metrics (number of routers in between) that _router1_ can "see", so now the _router3_ knows how to reach every one of them. Every router receives their neighbours' _Responses_ and depending on the lowest metric to reach some other non-neighbour route, specific router is selected as its next hop.

Double click on the _pc7_ node to open the console shell and execute:
```console
root@pc7:/ # ping 10.0.7.2
```

to ping the _host5_ node and check whether the routers work.

Next example shows what happens when one of the routers stops working.

_Terminate_ the current experiment, open the topology `imunes-examples/RIP/RIP1.imn` and you should see this:

![](http://imunes.net/images/rip1_topology.png)

_Execute_ the experiment, right click on the _router2_ node and use _Wireshark_ to capture traffic on the _eth2_ interface.

To show the _router2_ routing table, right click on the _router2_ node, open the _Quagga_ console shell (`vtysh`), press 'q' to enable command input and execute:

```console
router2# show ip rip
```

The output should be:
```console
router2# show ip rip
Codes: R - RIP, C - connected, S - Static, O - OSPF, B - BGP
Sub-codes:
      (n) - normal, (s) - static, (d) - default, (r) - redistribute,
      (i) - interface

     Network            Next Hop         Metric From            Tag Time
R(n) 0.0.0.0/0          10.0.7.2              2 10.0.7.2          0 02:51
C(i) 10.0.0.0/24        0.0.0.0               1 self              0
C(i) 10.0.1.0/24        0.0.0.0               1 self              0
R(n) 10.0.2.0/24        10.0.1.2              2 10.0.1.2          0 02:51
R(n) 10.0.3.0/24        10.0.0.1              2 10.0.0.1          0 02:51
R(n) 10.0.4.0/24        10.0.7.2              2 10.0.7.2          0 02:51
R(n) 10.0.5.0/24        10.0.1.2              3 10.0.1.2          0 02:51
R(n) 10.0.6.0/24        10.0.7.2              3 10.0.7.2          0 02:51
C(i) 10.0.7.0/24        0.0.0.0               1 self              0
```

If you ping the _server_ node from the _pc_ node, you will get the ping reply. According to the routing table, _router2_ should send every packet with the destination address for the 10.0.4.0/24 subnet on the _Next hop_ router 10.0.7.2 (_router7_). You can turn the _router7_ off by right clicking on the _router7_ node and selecting _Stop_. Now the _pc_ node will not be able to ping the _server_ node until routes are changed or _router7_ starts again.

You can also check every route status in the `vtysh` shell with the `show ip rip status` command.

## OSPF

Open the topology `imunes-examples/OSPF/OSPF.imn` and you should see this:

![](http://imunes.net/images/ospf_topology.png)

_Execute_ the experiment, right click on the _router2_ node and use _Wireshark_ to capture traffic on the _eth2_ interface.

You will see pairs of OSPF _Hello Packet_ packets for exchanging routes: from _router2_ to _router3_ and from _router3_ to _router2_.

Double click on the _pc7_ node to open the console shell and execute:
```console
root@pc7:/ # ping 10.0.7.2
```

to ping the _host5_ node and check whether the routers work.

Next example shows what happens when one of the routers stop working.

_Terminate_ the current experiment, open the topology `imunes-examples/OSPF/OSPF1.imn` and you should see this:

![](http://imunes.net/images/ospf1_topology.png)

_Execute_ the experiment, right click on the _router2_ node and use _Wireshark_ to capture traffic on the _eth2_ interface.

To show the _router2_ route table, right click on the _router2_ node, open the _Quagga_ console shell (`vtysh`), press 'q' to enable command input and execute:

```console
router2# show ip route
```

The output should be:

```console
router2# show ip route
Codes: K - kernel route, C - connected, S - static, R - RIP,
       O - OSPF, I - IS-IS, B - BGP, A - Babel,
       > - selected route, * - FIB route

O   10.0.0.0/24 [110/10] is directly connected, eth0, 00:00:08
C>* 10.0.0.0/24 is directly connected, eth0
O   10.0.1.0/24 [110/10] is directly connected, eth1, 00:00:08
C>* 10.0.1.0/24 is directly connected, eth1
O   10.0.7.0/24 [110/10] is directly connected, eth2, 00:00:08
C>* 10.0.7.0/24 is directly connected, eth2
C>* 127.0.0.0/24 is directly connected, lo0
O>* 127.0.0.1/32 [110/10] is directly connected, lo0, 00:00:08
```

If you ping the _server_ node from the _pc_ node, you will get the ping reply and if you check the table again, _router2_ should send every packet with the destination address for the 10.0.4.0/24 subnet via router 10.0.7.2 (_router7_). You can turn the _router7_ off by right clicking on the _router7_ node and selecting _Stop_. Now the _pc_ node will not be able to ping the _server_ node until routes are changed or _router7_ starts again.

You can also check every route status in the `vtysh` shell with the `show ip ospf` command.

## DHCP

Open the topology `imunes-examples/DHCP/DHCP.imn` and you should see this:

![](http://imunes.net/images/dhcp_topology.png)

_Execute_ the experiment and position yourself in the `imunes-examples/DHCP/` folder on your computer (not in virtual nodes). Run the command as `root`:

```console
# ./start_dhcp
```

Right click on the _PC3_ node and use _Wireshark_ to capture traffic on the _eth0_ interface.

Double click on the _PC3_ node and run:

```console
root@PC3:/ # dhclient eth0
```

To check if an IP address is assigned to the _PC3_ node, run the following command on the node:

```console
root@PC3:/ # ifconfig eth0
```

Stop the _Wireshark_ capture and locate the DHCP packets generated by the script `start_dhcp`.

## DNS, Mail and WEB

Open the topology `imunes-examples/DNS+Mail+WEB/NETWORK.imn` and you should see this:

![](http://imunes.net/images/dns_mail_web_topology.png)

### DNS
_Execute_ the experiment.

To run the DNS servers, position yourself in the `imunes-examples/DNS+Mail+WEB/` folder on your computer. Run the command:

```console
# ./start_dns
```

The script configures the DNS servers for the entire network.

To check the IP address of `mm.tel.fer.hr`, double click on the `pc.zpm.fer.hr` (node _pc_ in the _ZPM_ area) and run the following command:

```console
root@pc:/ # host -t A mm.tel.fer.hr
mm.tel.fer.hr has address 20.0.0.4
```
### Mail

If not already running, _Execute_ the experiment and start the DNS servers as explained above.
To run the SMTP and POP servers, position yourself in the `imunes-examples/DNS+Mail+WEB/` folder on your computer. Run the command:

```console
# ./start_mail
```

To see SMTP packets, start capturing packets on the _eth0_ interface of the node _mm_ and use _Sylpheed_ (right click on the _mm_ node and click `Mail client`) to send an e-mail to `imunes@zpm.fer.hr`. If running _Sylpheed_ for the first time, follow the wizard to create a mailbox before sending a message:
 - select _Create mailbox at the following default location_ (/root/Mail) -> OK
 - _Select account type_: `POP3` -> Forward
 - _Display name_: `Your Name`, _E-mail address_: `root@tel.fer.hr` -> Forward
 - _User ID_: `root`, _POP3 server_ & _SMTP server_: `www.tel.fer.hr` -> Forward
 - Close

Compose a custom message and send it to `imunes@zpm.fer.hr`.

After sending an e-mail, start capturing packets on the _eth0_ interface of the node _pc_ and use _Sylpheed_ to fetch a sent message. If running _Sylpheed_ for the first time, follow the same wizard as before to create a mailbox on _pc_:
 - select _Create mailbox at the following default location_ (/root/Mail) -> OK
 - _Select account type_: `POP3` -> Forward
 - _Display name_: `Imunes`, _E-mail address_: `imunes@zpm.fer.hr` -> Forward
 - _User ID_: `root`, _POP3 server_ & _SMTP server_: `www.zpm.fer.hr` -> Forward
 - Close

Press _Get_ to fetch the previously sent message (the password for user `imunes` is `imunes`). Open the received message.

The POP packets should be visible in the _Wireshark_.

### WEB

If not already running, _Execute_ the experiment and start the DNS servers as explained above.

To run the web servers (`lighttpd`), position yourself in the `imunes-examples/DNS+Mail+WEB/` folder on your computer. Run the command:

```console
# ./start_http
```

The script configures the web servers for the entire network.

To see HTTP packets, start _Wireshark_ on node _pc_ and its interface _eth0_. To make a HTTP connection, run _Firefox_ on node _pc_ by right clicking on it and clicking _Web Browser_. Type `www.tel.fer.hr` into the address field and wait for the page to load. You can also click on hyperlink `Link on ZPM` to make another HTTP connection.

## IPsec

Open the topology `imunes-examples/ipsec/ipsec44.imn` and you should see this:

![](http://imunes.net/images/ipsec_topology.png)

_Execute_ the experiment, right click on the _routerX_ node and use _Wireshark_ to capture traffic on any interface.

To configure and start `ipsec`, and also to establish a secure connection between routers _moon_ and _sun_, position yourself in the `imunes-examples/ipsec/` folder on your computer. Run the command:

```console
# ./start44.sh
```

Key exchange and security association packets should be then visible in _Wireshark_ and the output of the script should confirm that the secure connection is established successfully.

Double click on the _pc1_ node to open the console shell and execute:
```console
root@pc1:/ # ping 10.0.1.20
```

The _pc1_ node should get ping replies and _Wireshark_ should show `ESP` packets (encapsulated ping requests/replies) instead of plain ICMP packets.

This example uses IPv4 traffic going through IPv4 IPsec tunnel (as noted by the suffix -44 in the name). There are also other IPsec IMUNES topologies and scripts in this folder (with suffixes -46, -64 and -66), which are similar to this example, but use other traffic/tunnel combinations.