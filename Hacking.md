# Hacking Snabb Switch

The first step towards creating a clean and easy hacking setup is to document the actual existing hacking setup. Having said that...

### Download

```console
$ git clone --recursive git@github.com:SnabbCo/snabbswitch.git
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
OK
selftest: pci
Scanning PCI devices:
pciaddr         vendor  device  iface   status
0000:00:00.0    0x8086  0x1237  -       -
0000:00:01.0    0x8086  0x7000  -       -
0000:00:01.1    0x8086  0x7010  -       -
0000:00:01.3    0x8086  0x7113  -       -
0000:00:02.0    0x1013  0x00b8  -       -
0000:00:03.0    0x10ec  0x8139  eth0    up
0000:00:04.0    0x8086  0x10d3  eth1    down
0000:00:05.0    0x1af4  0x1001  -       -
Suitable devices: 
  0000:00:04.0
selftest: intel device 0000:00:04.0
Unbinding PCI device 0000:00:04.0 (eth1) from the operating system driver.
Waiting for linkup........... ok
Statistics for PCI device 0000:00:04.0:
           1,456,010 MPC        Missed Packets Count
             728,214 XONRXC     XON Received Count
             728,214 XOFFRXC    XOFF Received Count
          11,662,624 GPTC       Good Packets Transmitted Count
         746,408,832 GOTCL      Good Octets Transmitted Count
                 409 RNBC       Receive No Buffers Count
          93,212,224 TORL       Total Octets Received (Low)
         746,411,584 TOTL       Total Octets Transmitted (Low)
           1,456,442 TPR        Total Packets Received
          11,662,690 TPT        Total Packets Transmitted
          11,662,694 PTC64      Packets Transmitted [64 Bytes] Count
```

This will only work if you have taken care of these details:

- You have an unused Intel 82574L in your machine. (Unused means "down" interface or no driver assigned.)
- You have booted Linux with boot parameter `memmap=16M$0x10000000` to reserve memory for Snabb Switch. Note: In your Grub config you need to quote or escape that `$` sign, for example `\$`.

If you are developing in a virtual machine then you can [pass-through the PCI device](http://www.linux-kvm.org/page/How_to_assign_devices_with_VT-d_in_KVM) from the host to the guest. Then it's the guest that needs the `memmap` boot parameter.

Create an issue if you try this!

## Troubleshooting

### Getting compatible hardware

Here are some tips for getting Snabb Switch running on working hardware:

- Get a computer with a spare Intel 82574L ethernet controller port. You can start hacking even if this port is not connected: you can test in hardware loopback mode.
- Lease a [Hetzner EX6 server](http://www.hetzner.de/en/hosting/produkte_rootserver/ex6) for 69 Euro / month (+ 69 Euro setup). The EX6 uses an Asus P8BWS motherboard that has two 82574L ethernet ports (one used, one spare). This is the server that the initial driver has been developed on.
- Get any other Intel NIC and add support to Snabb Switch. This would make a great first hacking project. Create a Github Issue and you will get all the help you need. A simple and cheap option would be a [dual-port 1Gbps](http://www.newegg.com/Product/Product.aspx?Item=N82E16833106015) card with a normal Cat 5A cable. A more bad-ass option would be a dual-port 10Gbps [Intel X520-DA2](http://www.newegg.com/Product/Product.aspx?Item=N82E16833106044) with an [SFP+ cable](http://www.newegg.com/Product/Product.aspx?Item=N82E16812638003) to connect the ports.