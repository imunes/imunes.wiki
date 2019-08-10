## Ping
Open the topology `Examples/Ping/ping.imn` and you should see this:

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

Packets 1 and 2 are _ARP_ used by _pc1_ to find out the MAC address of its gateway router. After _pc1_ receives the address, it starts sending _ICMP_ packets. While it's sending them, _Wireshark_ should be able to 'see' the packets being sent (ping request) and received (ping reply) and that means the _server_ node is available.

## Traceroute
## RIP
## OSPF
## DHCP
## DNS
## IPsec