## Start an application

The typical way to run Snabb is to write the *config* to a file and execute that file.

The *config* controls the loading of applications, their configuration and how to link them together, see src/README.md for details.

The following is a basic example that loads the driver for Intel 82599 cards and links two ports (on one card) together in one direction.
```lua
#!/usr/bin/env snabb
local app       = require("core.app")
local config    = require("core.config")
local intel_app = require("apps.intel.intel_app")

function run(args)
   local c = config.new()
   config.app(c, "nic0", intel_app.Intel82599, { pciaddr = "0000:02:00.0" })
   config.app(c, "nic1", intel_app.Intel82599, { pciaddr = "0000:02:00.1" })
   config.link(c, "nic0.tx -> nic1.rx")
   app.configure(c)
   app.main()
end

run(main.parameters)
```
The application "nic0" represents one physical NIC. Packets arriving on the physical port will be transmitted by the application "nic0" over its "tx" port. We link the "tx" port of "nic0" to the "rx" port of "nic1". Packets received by the "nic1" application on its "rx" port will be transmitted over its physical port.

Use `lspci` to find the address of the NIC. A two port card will list two devices.
```
   02:00.0 Ethernet controller: Intel Corporation 82599EB 10-Gigabit SFI/SFP+ Network Connection (rev 01)
   02:00.1 Ethernet controller: Intel Corporation 82599EB 10-Gigabit SFI/SFP+ Network Connection (rev 01)
```
which matches up to `0000:02:00.0` and `0000:02:00.1` respectively, in the configuration.

Note how only one direction has been linked. Packets received on nic1 will not be handled and consequently dropped.

Instead of sending forwarding packets from one port to another, we can read packets from a pcap file and send out onto the network:

```lua
#!/usr/bin/env snabb
local app       = require("core.app")
local config    = require("core.config")
local intel_app = require("apps.intel.intel_app")

function run(args)
   local c = config.new()
   config.app(c, "nic0", intel_app.Intel82599, { pciaddr = "0000:02:00.0" })
   config.app(c, "nic1", intel_app.Intel82599, { pciaddr = "0000:02:00.1" })
   config.app(c, "pcap", PcapReader, "filename.pcap")
   config.link(c, "pcap.output -> nic1.rx")
   app.configure(c)
   app.main()
end

run(main.parameters)
```

Note how the input and output ports of each application doesn't have fixed names and it will differ between different applications.

Another example where we throw in a third application;
```lua
#!/usr/bin/env snabb
local app       = require("core.app")
local config    = require("core.config")
local intel_app = require("apps.intel.intel_app")

function run(args)
   local c = config.new()
   config.app(c, "nic0", intel_app.Intel82599, { pciaddr = "0000:02:00.0" })
   config.app(c, "nic1", intel_app.Intel82599, { pciaddr = "0000:02:00.1" })
   config.app(c, "pcap", PcapReader, "filename.pcap")
   config.app(c, "loop", basic_apps.Repeater)
   config.link(c, "pcap.output -> loop.input")
   config.link(c, "loop.output -> nic1.rx")
   app.configure(c)
   app.main()
end

run(main.parameters)
```
*pcap* will read a pcap, *loop* will take the packets and continuously loop them to nic1 which will send them over the network.

Now hack together your own application!