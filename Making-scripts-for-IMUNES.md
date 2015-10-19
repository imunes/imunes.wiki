## Batch mode
IMUNES experiments can be started without GUI, by using the batch option:

```console
# imunes -b topology.imn
Creating nodes...
100.0%                                          
Creating links...
100.0%                                          
Configuring nodes...
100.0%                                          
Network topology instantiated in 2.378 seconds (5 nodes and 4 links).
Experiment ID = i13a3
```

## Automation tools
IMUNES includes the following tools that enable easy scripting for virtual topologies:
 - `himage` - runs a shell or command directly in a virtual node
 - `hcp` - copies files to/from (between) virtual nodes (i.e. copying config, log files)
 - `vlink` - alters all link properties (bandwidth, delay, BER, duplicate) - __works only on FreeBSD__
 - cleanupAll - shuts down __all__ running experiments:
```console
# cleanupAll
Terminating processes...
Shutting down netgraph node 
Shutting down vimages...
Cleanup completed in 1 seconds.
```

### himage

### hcp

### vlink