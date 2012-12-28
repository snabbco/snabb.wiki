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

If you are developing in a virtual machine then you can [pass-through the PCI device](http://communities.intel.com/message/156352#156352) from the host to the guest. Then it's the guest that needs the `memmap` command and the guest is where you need to run `lspci -v` to check the PCI address.

Create an issue if you try this!