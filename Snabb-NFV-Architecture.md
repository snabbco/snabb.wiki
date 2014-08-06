Snabb NFV is deployed with components on the Network Node, the Database Node, and the Compute Nodes.

![Snabb NFV: overview](http://imgur.com/rwLWVe6.png)

The software components for each node are shown below.

## Network node

![Snabb NFV: network node](http://imgur.com/gArCd5m.png)

The **Snabb NFV ML2 Mechanism Driver** is deployed on the Network Node. This is a Python program that runs inside OpenStack Neutron. The Snabb mechanism driver implements *port binding* to assign selected ports to Snabb NFV. You can also run other mechanism drivers in parallel and bind other ports to those.

The Snabb NFV mechanism driver is most similar to the OpenDaylight mechanism driver.

## Database node

![Snabb NFV: database node](http://imgur.com/ePK0RpM.png)

## Compute node

![Snabb NFV: compute node](http://imgur.com/0qkhQkA.png)