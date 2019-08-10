Jump to:
 - [Ping](#Ping)
 - [Traceroute](#Traceroute)
 - [RIP](#RIP)
 - [OSPF](#OSPF)
 - [DHCP](#DHCP)
 - [DNS](#DNS)
 - [IPsec](#IPsec)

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
## OSPF
## DHCP
## DNS
## IPsec