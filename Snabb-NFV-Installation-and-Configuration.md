(See [[Snabb NFV Architecture]] for background.)

## Network node

Install and enable the Snabb NFV mechanism driver for Neutron.

## Database node

Install the [`snabb-sync-master`](https://github.com/SnabbCo/snabbswitch/blob/master/src/designs/neutron/neutron-sync-master) script. This daemon will snapshot the Neutron MySQL tables and make them available for sync. The script reads its configuration from the following environment variables:

| Variable            | Default | Meaning |
| ------------------- | ------- | ------- |
| `DB_USER`           || MySQL database username for accessing Neutron tables|
| `DB_PASSWORD`       || MySQL database password.
| `DB_DUMP_PATH`      || Path where the database sync snapshot should be created.    NOTE: Must be writable by the mysql unix user.
| `DB_HOST`           |`localhost`| MySQL database hostname.
| `DB_PORT`           |`3306`| MySQL database port number.
| `DB_NEUTRON`        |`neutron_ml2`| MySQL database name containing Neutron configuration.
| `DB_NEUTRON_TABLES` |(all relevant)|MySQL tables to synchronized (space-separated list).
| `SYNC_LISTEN_HOST`  |`localhost`| Host/address for this sync master daemon to listen on.
| `SYNC_LISTEN_PORT`  |`9418`|Port number for this sync master daemon to listen on.

Example:

```
DB_USER=mysql
DB_PASSWORD=mysql
DB_DUMP_PATH=/var/snabbswitch/sync-master/neutron
SYNC_LISTEN_HOST=syncmasterhost
```
## Compute node

### Server setup

The Snabb NFV data plane requires compute nodes to have a specific hardware and kernel setup. These requirements are based on the standard recommendations from Intel for high performance data planes. (See [Intel DPDK](http://dpdk.org/doc/intel/dpdk-start-linux-1.7.0.pdf) recommendations for more background.)

#### Hardware setup:

1. Network interfaces based on Intel 82599 ethernet controller.
2. Network cards in suitable PCIe slots (typically PCIe 2.0/3.0 x8).
3. Network cards connected to CPUs (NUMA nodes) as desired. For example, spread equally between nodes.

#### Reserve CPU cores for Snabb Switch

Snabb Switch traffic processes run on dedicated CPU cores. The peak performance configuration is to reserve one core (and its hyperthread) for each 10G network port.

For example, on the server:

* 2 x Xeon E5-2699v3 CPUs (36 cores / 72 threads)
* 8 x 10G ports (4 per CPU / NUMA node)

You could reserve these resources:

* CPU cores 0-3 (CPU0) and 18-21 (CPU1).
* Corresponding Hyperthreads 36-39 (CPU0) and 54-57 (CPU1). (If Hyperthreads are enabled in hardware.)

The details of how to reserve CPUs and assigned them to Snabb Switch processes are given below.

#### Kernel parameters setup

1. Disable the IOMMU: `intel_iommu=off`.
2. Enable 1GB huge pages: `default_hugepagesz=1G hugepagesz=1G`.
3. Reserve all memory for virtual machines as huge pages. Example for 256 x 1GB pages: `hugepages=256`.
4. Reserve CPU cores for Snabb Switch traffic processes by isolating them from the Linux scheduler. Based on the example above: `isolcpus=0-3,18-21,36-39,54-57`.

On Ubuntu 14.04 this could be accomplished with this line in `/etc/default/grub`:

    GRUB_CMDLINE_LINUX_DEFAULT="default_hugepagesz=1G hugepagesz=1G hugepages=256 intel_iommu=off isolcpus=0-3,18-21,36-39,54-57"

### Sync agent

Install the [`neutron-sync-agent`](https://github.com/SnabbCo/snabbswitch/blob/master/src/designs/neutron/neutron-sync-agent). This daemon will download updated Neutron database table snapshots and translate them into updated configuration files for the local traffic daemons (below). The sync agent reads its configuration from the following environment variables:

| Variable            | Default | Meaning |
| ------------------- | ------- | ------- |
| `NEUTRON_DIR`       | `/var/snabbswitch/neutron` | Directory to store Neutron database snapshots. |
| `SNABB_DIR`         | `/var/snabbswitch/networks` | Directory to store configuration files for traffic processes. |
| `NEUTRON2SNABB`     | | Path to the `neutron2snabb` helper program. This program performs the translation of the Neutron database into the relevant configuration file for each traffic process. |
| `SYNC_HOST`         | | Sync master daemon host address. |
| `SYNC_PATH`         | | Path name of the configuration on the SYNC server. (Same as basename of `DB_DUMP_PATH` on the sync master.) |
| `SYNC_INTERVAL`     | 1 (second) | Time interval between synchronization checks (in seconds). |

Example:

```
SYNC_HOST=syncmasterhost
SYNC_PATH=neutron
NEUTRON2SNABB=neutron2snabb # Find with PATH
```

### Traffic processes

Setup one traffic process for each physical port:

```
snabbnfv-traffic 0000:07:00.0 \
                 /var/snabbswitch/network/port0 \
                 /var/snabbswitch/vhost-user-sockets
```

Each traffic process should be started using _numactl_ to be pinned
to a particular NUMA node and CPU. We define a file that describes the
mapping of PCI addresses to NUMA nodes in CPU. The file is in _/etc/default/snabb-nfv-traffic_. An example content of the file

```
#<PCI-address> <NUMA node> <CPU affinity>
0000:01:00.0   0           0
0000:03:00.0   0           2
0000:05:00.0   0           4
0000:82:00.0   1           12
0000:84:00.0   1           14
0000:86:00.0   1           16
```