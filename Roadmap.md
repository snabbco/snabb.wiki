## Braindump: The anatomy of a Cloud Switch

### Hardware ethernet
- Intel 10G [working]. For production deployments.
- Intel 1G [working]. For hackers' home labs.

### Linux kernel interface
- virtio ring support [working]
- /dev/vhost-net tuntap acceleration [working]
- /dev/vhost-net raw socket acceleration [not done]
- Extensions: indirect descriptors and offload support [not done]

### KVM interface [slow progress]
- Option A:
    - FUSE-based [not done]. Create /dev/net/tun and /dev/vhost-net replacements in snabbswitch.
- Option B:
    - Hack QEMU [not done]. Add support to speak "vhost" towards a userspace process instead of the kernel.

### Ethernet switch
- Forwarding engine [prototyped].
- STT [working; not merged].
- Bonding (EtherChannel) [not done]. At least support use case of active/backup links to redundant switches.

### Operation and maintenance
- Logging [not done]. Syslog?
- Counters [not done]. Interface statistics, event counters, etc.
- Interrogation [not done]. Run arbitrary Lua code in a throw-away fork() and print results?

### OpenStack
- Quantum plugin [not started]. Python code in OpenStack to export the abstract network topology from MySQL into a snabbswitch config file.
- Virtual network implementation [not started]. Read the config file and "make it so".

### Optimization
- Profiling support [partly working]. `snabbswitch -p` and `perf top`. It would be really fun to get detailed metrics like "bytes of DRAM access per byte of Ethernet throughput" and "Average number of L1/L2/L3 cache misses per packet" and so on.
- Benchmark [mostly not done]. Create reference benchmarks based on variables for packet size, # ethernet ports, # CPU cores.
- Data sheet [not started]. State conservative/dependable performance for a set of reference Snabb Switch platform/workload/configuration options.

### Documentation aka snabbswitch.pdf
- PDF generation [done].
- Write code and editing for reading:
    - [drafted] Memory
    - [drafted] PCI
    - [rough] Hardware device drivers
    - [rough] Linux vhost
    - [no code] KVM
    - [no code] OpenStack
    - [no code] Diagnostics
