Test scenarios for OpenStack networking based on "zones". These are suggestions for tests that could be performed manually and/or coded into [OpenStack Tempest](http://docs.openstack.org/developer/tempest/overview.html) scenario tests.

## Configure neutron server

Enable type `zone` and mechanism `snabb` drivers in `/etc/neutron/neutron.conf`:

```
[ml2]
type_drivers = local,zone
mechanism_drivers = logger,snabb

[ml2_snabb]
zone_definition_file = /etc/neutron/ml2_zones.txt```
```

Create the zone definition file `/etc/neutron/ml2_zones.txt`. This file has syntax `hostname|portname|zone|vlan|subnet` and tells Neutron how the physical network is setup:

* How many 10G NICs each compute host has. (So Neutron can connect a virtual machine to a suitable port.)
* For each 10G NIC, the appropriate VLAN and subnet to use for each zone. (So that the virtual machine can be assigned a VLAN and IP address that match the physical port.)

Here is an example `/etc/neutron/ml2_zones.txt` for one compute host `compute01` with two physical ports and zones 1-3 available:

```
compute01|port1|1|101|2003:0:1::
compute01|port1|2|102|2003:0:2::
compute01|port1|3|103|2003:0:3::
compute01|port2|1|201|2003:1:1::
compute01|port2|1|202|2003:1:2::
compute01|port2|1|202|2003:1:3::
````

## Create Neutron base networks and subnets

```
neutron net-create ...
neutron subnet-create ...
...
```

## Test scenarios

### Boot VM with one NIC

```
nova boot -nic x
