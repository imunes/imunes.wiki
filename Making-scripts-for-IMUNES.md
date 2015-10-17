## Batch mode
IMUNES experiments can be started without GUI, by using the batch option:

```console
# imunes -b topology.imn
Creating nodes...
pc1 router1 router2 pc2 router3 
Creating links...
l0 l2 l1 l3 
Configuring nodes...
n0 n1 n2 n3 n4 
Network topology instantiated in 0 seconds (5 nodes and 4 links).
Experiment ID = i95350
```

## Automation tools
IMUNES includes the following tools that enable easy scripting for virtual topologies:
 - himage - runs a shell or command directly in a virtual node
 - hcp - copies files to/from (between) virtual nodes (i.e. copying config, log files)
 - vlink - alters all link properties (bandwidth, delay, BER, duplicate)
 - cleanupAll - shuts down __all__ running experiments

```console
# cleanupAll
Terminating processes...
Shutting down netgraph node 
Shutting down vimages...
Cleanup completed in 1 seconds.
```