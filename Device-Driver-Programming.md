Snabb Switch has a [built-in Ethernet device driver](http://blog.lukego.com/blog/2013/01/05/kernel-bypass-networking-in-snabb-switch/). Device driver programming has a reputation for being hard, but don't worry about that. The hardest part is usually integrating your new code into a large and complex operating system kernel and learning all of its special rules and restrictions. Thankfully we don't have to do that: our driver is entirely ordinary userspace LuaJIT code. Hardware can still be a bit tricky, especially when it doesn't do what you want and you can't insert print() statements into it, but then that is half the fun ;-)

There are only two basic concepts that you need to understand the Snabb Switch Ethernet driver: Direct Memory Access (DMA) and Memory-Mapped I/O (MMIO). Then you can understand the hardware itself and the device driver.

## Direct Memory Access (DMA)

[Direct Memory Access](http://en.wikipedia.org/wiki/Direct_memory_access) means that the RAM in your computer can be accessed both by the CPU and by other hardware like your network card. That means that the same memory can be used directly by the NIC to store an incoming packet, by the CPU to process and make decisions, and by the NIC again to transmit an outgoing packet. Hardware and software often communicate with each other by writing information to shared memory areas for the other to see.

Hardware only understands physical memory addresses. Thankfully every virtual memory address in the Snabb Switch process has a stable physical location so we can translate any pointer into a physical address for hardware to use by calling `memory.map(mypointer)`.

Snabb Switch uses the following mechanisms for DMA:

* `mlockall()` system call to obtain a stable virtual-physical mapping for the whole process.
* `/proc/self/pagemap` to translate virtual to physical addresses. See `map()` in [core/memory.lua](https://github.com/SnabbCo/snabbswitch/blob/master/src/core/memory.lua) and `phys_page()` in [core/memory.c](https://github.com/SnabbCo/snabbswitch/blob/master/src/core/memory.c) for details.
* `mmap()` of `/dev/mem` to access raw physical memory for packet buffers (but we'll find a better way to do this soon).

## Memory-Mapped I/O (MMIO)

[Memory-Mapped I/O](http://en.wikipedia.org/wiki/Memory-mapped_I/O) means that reads and writes at certain "register" memory addresses are really implemented as callbacks into hardware instead of normal RAM, even though software accesses them with ordinary memory pointers. This is the signaling mechanism that software uses to control hardware.

Here are some examples of how hardware registers are used with Intel NICs:

* Statistics registers can be read for a 32-bit count of various kinds of events: transmitted packets, received packets, dropped packets, etc. Reading one of these registers returns the current 32-bit count and automatically resets the count to 0.
* Transmit and receive registers are used to communicate which parts of available memory are ready for DMA. The TDT (Transmit Descriptor Tail) register tells hardware how many transmit requests software has written into memory for DMA, and the TDH (Transmit Descriptor Head) register reports back to software how many of these requests have been processed.
* The Device Control Register (CTRL) can be written with values to cause actions. For example, writing with bit #26 set (e.g. value 0x4000000) will cause the NIC to perform a full hardware reset.

Hardware registers are made accessible by pointers within the Snabb Switch process by making an `mmap()` system call to a file in the Linux `/sys/bus/pci/devices` [sysfs filesystem](http://en.wikipedia.org/wiki/Sysfs). See `map_pci_memory()` in [lib/hardware/pci.lua](https://github.com/SnabbCo/snabbswitch/blob/master/src/lib/hardware/pci.lua) for the frontend and `map_pci_resource()` in [lib/hardware/pci.c](https://github.com/SnabbCo/snabbswitch/blob/master/src/lib/hardware/pci.c) for the backend.

## The hardware and device driver

Snabb Switch starts off by supporting Intel network cards. Intel is a good choice because they work well, they are cheap and widely available, they are very well documented, and they are very compatible from one generation to the next e.g. 1Gbps to 10Gbps.

The [Intel 82574L data sheet](http://ark.intel.com/products/32209/Intel-82574L-Gigabit-Ethernet-Controller) is the reference documentation describing all the registers and shared memory data structures for DMA.

The complete Snabb Switch device driver is found in [apps/intel/intel10g.lua](https://github.com/SnabbCo/snabbswitch/blob/master/src/apps/intel/intel10g.lua) with a little glue from [lib/hardware/pci.lua](https://github.com/SnabbCo/snabbswitch/blob/master/src/lib/hardware/pci.lua).