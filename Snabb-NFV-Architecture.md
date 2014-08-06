Snabb NFV is deployed with components on the Network Node, the Database Node, and the Compute Nodes.

![Snabb NFV: overview](http://imgur.com/rwLWVe6.png)

The software components for each node are shown below.

## Network node

![Snabb NFV: network node](http://imgur.com/gArCd5m.png)

The **Snabb NFV ML2 Mechanism Driver** is deployed on the Network Node. This is a Python program that runs inside OpenStack Neutron. The Snabb mechanism driver implements *port binding* to assign selected ports to Snabb NFV. You can also run other mechanism drivers in parallel and bind other ports to those.

The Snabb NFV mechanism driver is most similar to the OpenDaylight mechanism driver.

## Database node

![Snabb NFV: database node](http://imgur.com/ePK0RpM.png)

The **Snabb NFV Sync Master** runs on the database node. This is a daemon that periodically captures a consistent snapshot of the Neutron configuration and makes it available for synchronisation of the network.

The sync master is implemented by a shell script called [neutron-sync-master](https://github.com/SnabbCo/snabbswitch/blob/master/src/designs/neutron/neutron-sync-master). The database is snapshotted into CSV files with `mysqldump` and published for synchronisation using `git`.

## Compute node

The **Snabb NFV Sync Agent** and one or more *Snabb NFV Traffic** processes run on each compute node.

![Snabb NFV: compute node](http://imgur.com/0qkhQkA.png)