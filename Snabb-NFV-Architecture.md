Snabb NFV is deployed for OpenStack with components on the Network Node, the Database Node, and the Compute Nodes.

![Snabb NFV: overview](http://imgur.com/rwLWVe6.png)

The overall design goal is to distribute a consistent snapshot of the Neutron network configuration to every node at a reasonable interval (e.g. one second) and to behave in a reasonable and predictable way when any node fails, restarts, or slows down.

## Network node

![Snabb NFV: network node](http://imgur.com/gArCd5m.png)

The **Snabb NFV ML2 Mechanism Driver** is deployed on the Network Node. This is a Python module that runs inside OpenStack Neutron. The Snabb mechanism driver implements *port binding* to assign selected ports to Snabb NFV. You can also run other mechanism drivers in parallel and bind other ports to those.

The Snabb NFV mechanism driver is most similar to the OpenDaylight mechanism driver.

## Database node

![Snabb NFV: database node](http://imgur.com/ePK0RpM.png)

The **Snabb NFV Sync Master** runs on the database node. This is a daemon that periodically captures a consistent snapshot of the Neutron configuration and makes it available for synchronisation over the network.

The sync master is implemented by a shell script called [neutron-sync-master](https://github.com/SnabbCo/snabbswitch/blob/master/src/designs/neutron/neutron-sync-master). The database is periodically snapshotted into CSV files with `mysqldump` and published for synchronisation using `git`. The snapshot interval is configurable and defaults to once per second.

## Compute node

![Snabb NFV: compute node](http://imgur.com/0qkhQkA.png)

The Sync Agent and one or more Snabb NFV Traffic processes run on each compute node.

The **Snabb NFV Sync Agent** daemon periodically polls the Sync Master for an updated Neutron configuration. Each time the Neutron configuration changes the Sync Agent generates new configuration files for each of the Snabb NFV Traffic processes that are affected.

The sync agent is a shell script called [neutron-sync-agent](https://github.com/SnabbCo/snabbswitch/blob/master/src/designs/neutron/neutron-sync-agent) and uses the [neutron2snabb](https://github.com/SnabbCo/snabbswitch/blob/master/src/designs/neutron/neutron2snabb) program to translate the master Neutron configuration into individual configuration files for each local traffic process.

Each **Snabb NFV Traffic** process performs packet processing between one physical network port (PCI device) and all of the virtual machines connected to that port. Each traffic process loads its configuration from an individual file in its own native format. The running configuration is automatically updated when the configuration file changes.

For the standard high-performance deployment scenario each traffic process runs on a dedicated CPU core. In environments with more modest I/O requirements it is possible to assign multiple ports to the same traffic process or to assign hyperthreads instead of full CPU cores.