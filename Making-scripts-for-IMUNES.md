## Batch mode
IMUNES experiments can be started and stopped without GUI, by using the batch option:

```console
### Start experiment
# imunes -b topology.imn
Creating nodes...
100.0%                                          
Creating links...
100.0%                                          
Configuring nodes...
100.0%                                          
Network topology instantiated in 2.378 seconds (5 nodes and 4 links).
Experiment ID = i29bf

### Stop experiment with Experiment ID i29bf
# imunes -b -e i29bf
Using experiment ID 'i29bf'.
Stopping ngraphs and vimages...
100.0%                                          
Destroying links...
100.0%                                          
Shutting down vimages...
100.0%                                          
Cleanup completed in 0.979 seconds.
```

## Automation tools
IMUNES includes the following tools that enable easy scripting for virtual topologies:
 - `himage` - runs a shell or command directly in a virtual node
 - `hcp` - copies files to/from (between) virtual nodes (i.e. copying config, log files)
 - `vlink` - alters all link properties (bandwidth, delay, BER, duplicate) - __works only on FreeBSD__
 - `cleanupAll` - shuts down __all__ running experiments:

### himage
The `himage` command is a wrapper:
- for `jls` and `jexec` tools on FreeBSD:
- for `docker ps` and `docker exec` commands on Linux

The main usage scenario of `himage` is to run applications in IMUNES nodes without GUI by using node names (i.e. pc1, router1, dnsServer, ...) instead of node identificators (i.e. n0, n1, ...).

Running a command inside the node named `pc1` in the current topology (must be ran as root):
```console
# himage pc1 ls
bin   boot.conf  etc   lib    media  opt      proc  run   srv  tmp  var
boot  dev	 home  lib64  mnt    out.log  root  sbin  sys  usr
```
If there are multiple experiments running with the same node names then a warning will be issued:
```console
### FreeBSD output
# himage pc1 ls
Error: pc1 is not a unique name.
It is used (at least) for nodes:
JID	Name    	Hostname
5234	ie418.n3	pc1
5239	id622.n3	pc1

### Linux output
# himage pc1 ls
Error: pc1 is not a unique name.
It is used (at least) for nodes:
            pc1   93d4bf80a282b...     /ie418.n3
            pc1   789d08c576555...     /id622.n3

```
Now you need to specify the experiment ID (i.e. `@id622`) you want to run the command in:
```console
# himage pc1@id622 ls
bin        dev	 lib	mnt	 proc  sbin  tmp
boot	   etc	 lib64	opt	 root  srv   usr
boot.conf  home  media	out.log  run   sys   var
```
To see the list of running experiments with experiment node names run the following:
```
# himage -l
id622 (pc2 pc1 router3 router2 router1)
ie418 (pc2 pc1 router3 router2 router1)
```
Additional information about experiment nodes can be found using the other `himage` options:
```console
# himage -v pc1 # full jail or docker name
i7636.n3
# himage -n pc1 # jail or docker node name
n3
# himage -e pc1 # node experiment id
i7636
# himage -i pc1 # jail id on FreeBSD
5234
# himage -i pc1 # docker id on Linux
93d4bf80a282bd029495f4f78f11423d777ac4676e4d419825a3638797cd70e9
```
### hcp
The `hcp` command is a wrapper around the standard `cp` command. It uses node names to refer to virtual node root partitions.
```console
# hcp router1:boot.conf .
# hcp start_script.sh router1:/root/
```
The command can also be used to copy files between virtual nodes and between experiments (using the same notation as `himage`):
```console
# hcp router1:boot.conf router2:root/
# hcp router1@i84ec:root/start_script.sh router1@i56ad:root/
```
### vlink (only on FreeBSD)
The `vlink` command is a wrapper around `ngctl`, netgraph tool used to create links between virtual nodes in IMUNES.

`vlink` is used to change link parameters. The following link parameters are available:
- bandwidth (bps, bits-per-second)
- bit-error rate, BER (number of bits in which one error will occur)
- delay (microseconds)
- packet duplication (%, percentage of packets that will be duplicated)

A link is identified by the endpoint node names. The link between pc1 and pc2 is identified by `pc1-pc2` or `pc2-pc1`.
```console
Usage:
vlink [options] link_name[@eid]
options:
 -bw value            set link bandwidth (bps) <>
 -BER value           set link BER (1/value) <>
 -dly value           set link delay (us) <>
 -dup value           set link duplicate (%) <>
 -r                   set link settings to default values
 -e value             specify experiment ID <>
 -eid value           specify experiment ID <>
 -?                   Print this message
```
Setting the bandwidth to 10 Mb/s with a delay of 30 ms to the link connecting router1 and pc1:
```console
# vlink -bw 10000000 -dly 30000 router1-pc1
```
Generate an error on one bit in a million:
```console
# vlink -BER 1000000 router1-pc1
```
Set packet duplication to 20%:
```console
# vlink -dup 20 router1-pc1
```
Modifying a link in a specific experiment (i.e. Experiment ID = i56ad):
```console
# vlink -dup 20 router1-pc1@i56ad
```
To reset the link settings to the default values the `-r` flag is used:
```console
# vlink -r router1-pc1@i56ad
```
### cleanupAll
`cleanupAll` shuts down all running experiments:
```console
# cleanupAll
Cleaning experiment with eid i29bf.
Using experiment ID 'i29bf'.
Stopping ngraphs and vimages...
100.0%                                          
Destroying links...
100.0%                                          
Shutting down vimages...
100.0%                                          
Cleanup completed in 0.979 seconds.
```
