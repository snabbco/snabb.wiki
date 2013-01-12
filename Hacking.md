# Hacking Snabb Switch

### Download

```console
$ git clone --recursive https://github.com/SnabbCo/snabbswitch.git
```

This downloads the Snabb Switch source code plus its dependencies ([deps/](https://github.com/SnabbCo/snabbswitch/tree/master/deps)) as Git submodules.

### Compile

```console
$ cd snabbswitch; make
...
Firmware: 532K snabbswitch
```

Now you have a statically linked Snabb Switch binary called `src/snabbswitch`.

### Run

```console
$ sudo src/snabbswitch
selftest: memory
Kernel HugeTLB pages (/proc/sys/vm/nr_hugepages): 0
  Allocating a 2MB HugeTLB: Got 2MB at 0x1fc00000
  Allocating a 2MB HugeTLB: Got 2MB at 0x36000000
  Allocating a 2MB HugeTLB: Got 2MB at 0x35c00000
  Allocating a 2MB HugeTLB: Got 2MB at 0x27800000
Kernel HugeTLB pages (/proc/sys/vm/nr_hugepages): 4
HugeTLB page allocation OK.
Virtual->Physical mapping test...
Virtual->Physical mapping OK.
selftest: pci
Scanning PCI devices:
pciaddr         vendor  device  iface   status
0000:00:00.0    0x8086  0x1237  -       -
0000:00:01.0    0x8086  0x7000  -       -
0000:00:01.1    0x8086  0x7010  -       -
0000:00:01.3    0x8086  0x7113  -       -
0000:00:02.0    0x1013  0x00b8  -       -
0000:00:03.0    0x10ec  0x8139  eth0    up
0000:00:04.0    0x8086  0x10d3  -       -
0000:00:05.0    0x1af4  0x1001  -       -
Suitable devices: 
  0000:00:04.0
selftest: intel device 0000:00:04.0
NIC transmit test
intel selftest: pciaddr=0000:00:04.0 secs=1
Waiting for linkup............ ok
Generating traffic for 1 second(s)...
Statistics for PCI device 0000:00:04.0:
           1,204,197 GPTC       Good Packets Transmitted Count
          77,069,440 GOTCL      Good Octets Transmitted Count
          77,072,704 TOTL       Total Octets Transmitted (Low)
           1,204,272 TPT        Total Packets Transmitted
           1,204,276 PTC64      Packets Transmitted [64 Bytes] Count
NIC transmit+receive loopback test
intel selftest: pciaddr=0000:00:04.0 secs=1 receive=true loopback=true
Waiting for linkup.............. ok
Generating traffic for 1 second(s)...
Statistics for PCI device 0000:00:04.0:
             239,166 MPC        Missed Packets Count
             809,801 PRC64      Packets Received [64 Bytes] Count
             810,051 GPRC       Good Packets Received Count
           1,053,699 GPTC       Good Packets Transmitted Count
          52,095,808 GORCL      Good Octets Received Count
          67,437,504 GOTCL      Good Octets Transmitted Count
                  36 RNBC       Receive No Buffers Count
          67,439,296 TORL       Total Octets Received (Low)
          67,439,616 TOTL       Total Octets Transmitted (Low)
           1,053,750 TPR        Total Packets Received
           1,053,753 TPT        Total Packets Transmitted
           1,053,755 PTC64      Packets Transmitted [64 Bytes] Count
```

This is what you see if you have an unused Intel 82574L NIC in your machine at least. Otherwise the switch should scan the PCI and report that no usable network cards are available. 

Create an issue if you try this!

## Troubleshooting

### Returning the NIC back to the OS

The selftest code will unbind NIC interfaces from the OS and doesn't rebind them. That means you won't see them in `ifconfig` or `ip link` anymore, for example. If you want to give a device back to the kernel driver, then do this (with the right PCI address, of course):

```
$ echo '0000:00:04.0' > /sys/bus/pci/drivers/e1000e/bind
```

### Getting compatible hardware

Here are some tips for getting Snabb Switch running on working hardware:

- Get a computer with a spare Intel 82574L ethernet controller port. You can start hacking even if this port is not connected: you can test in hardware loopback mode.
- Lease a [Hetzner EX6 server](http://www.hetzner.de/en/hosting/produkte_rootserver/ex6) for 69 Euro / month (+ 69 Euro setup). The EX6 uses an Asus P8BWS motherboard that has two 82574L ethernet ports (one used, one spare). This is the server that the initial driver has been developed on.
- Get any other Intel NIC and add support to Snabb Switch. This would make a great first hacking project. Create a Github Issue and you will get all the help you need. A simple and cheap option would be a [dual-port 1Gbps](http://www.newegg.com/Product/Product.aspx?Item=N82E16833106015) card with a normal Cat 5A cable. A more bad-ass option would be a dual-port 10Gbps [Intel X520-DA2](http://www.newegg.com/Product/Product.aspx?Item=N82E16833106044) with an [SFP+ cable](http://www.newegg.com/Product/Product.aspx?Item=N82E16812638003) to connect the ports.