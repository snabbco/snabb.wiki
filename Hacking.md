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
$ src/snabbswitch
selftest
Initializing controller..
Waiting for linkup.............. ok
Statistics for PCI device 0000:00:04.0:
             999,543 MPC        Missed Packets Count
                 409 PRC127     Packets Received [65-127 Bytes] Count
                 409 GPRC       Good Packets Received Count
           1,000,000 GPTC       Good Packets Transmitted Count
              27,812 GORCL      Good Octets Received Count
          68,000,000 GOTCL      Good Octets Transmitted Count
                 409 RNBC       Receive No Buffers Count
          68,000,000 TORL       Total Octets Received (Low)
          68,000,000 TOTL       Total Octets Transmitted (Low)
           1,000,000 TPR        Total Packets Received
           1,000,000 TPT        Total Packets Transmitted
           1,000,000 PTC127     Packets Transmitted [65-127 Bytes] Count
```

This will only work if you have taken care of these details:

- You have an unused Intel 82574L Ethernet controller with PCI address `0000:00:04.0`.
- You have unbound the default device driver from this ethernet device with the command: `echo 0000:00:04.0 > '/sys/bus/pci/devices/0000:00:04.0/subsystem/drivers/e1000e/unbind'`
- You have booted Linux with boot parameter `memmap=16M$0x10000000` to reserve memory for Snabb Switch.

If your ethernet controller has a different PCI address (check with `lspci -v`) then you need to substitute that address in the commands above _and_ in [src/selftest.lua](https://github.com/SnabbCo/snabbswitch/blob/master/src/selftest.lua).

If you are developing in a virtual machine then you can [pass-through the PCI device](http://www.linux-kvm.org/page/How_to_assign_devices_with_VT-d_in_KVM) from the host to the guest. Then it's the guest that needs the `memmap` boot parameter and the guest is where you need to run `lspci -v` to check the PCI address for Snabb Switch.

Create an issue if you try this!

## Troubleshooting

### Getting compatible hardware

Here are some tips for getting Snabb Switch running on working hardware:

- Get a computer with a spare Intel 82574L ethernet controller port. You can start hacking even if this port is not connected: you can test in hardware loopback mode.
- Lease a [Hetzner EX6 server](http://www.hetzner.de/en/hosting/produkte_rootserver/ex6) for 69 Euro / month (+ 69 Euro setup). The EX6 uses an Asus P8BWS motherboard that has two 82574L ethernet ports (one used, one spare). This is the server that the initial driver has been developed on.
- Get any other Intel NIC and add support to Snabb Switch. This would make a great first hacking project. Create a Github Issue and you will get all the help you need. A simple and cheap option would be a [dual-port 1Gbps](http://www.newegg.com/Product/Product.aspx?Item=N82E16833106015) card with a normal Cat 5A cable. A more bad-ass option would be a dual-port 10Gbps [Intel X520-DA2](http://www.newegg.com/Product/Product.aspx?Item=N82E16833106044) with an [SFP+ cable](http://www.newegg.com/Product/Product.aspx?Item=N82E16812638003) to connect the ports.