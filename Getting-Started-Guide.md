# Snabb Switch Getting Started Guide 

## Introduction 
Welcome to Snabb Switch, a software switch for the NFV 
world! The purpose of this guide is to prepare end users in compiling 
and running Snabb Switch for the first time. We'll delve into several 
aspects of Snabb Switch at a high level prior to implementing a specific 
network function using the Snabb Switch concept of an app. 

## Prerequisites 
Running the code in this guide requires a recent 
distribution of Linux. The examples were written on a fresh install of a 
64-bit Ubuntu 14.04 distribution on an IaaS virtual machine. There is no 
requirement for a hardware NIC supported by Snabb Switch for these examples. 

## Downloading, Compiling, and Installing Snabb Switch 
The following commands clone the Snabb Switch repository, compile the software, and
install the `snabb` executable. Note that the output of the commands is omitted.

```
sudo apt-get update
sudo apt-get -y install build-essential git
git clone --recursive https://github.com/SnabbCo/snabbswitch.git
cd snabbswitch
make
```

## Running Snabb Switch 
The source tree includes Snabb Switch apps that  we'll use for the first
example. The two apps are: 

1. PcapReader - This app reads packets from a pcap file. 
2. RawSocket - This app communicates with network interfaces without a need
for a 10G NIC. 

These apps will be linked together in a directed graph. The output of 
PcapReader will be sent to the input of RawSocket. Apps have ports that 
are usually named "Rx" and "Tx", to denote the input and output 
directions. In the upcoming example, the RawSocket app follows this 
convention while the PcapReader app uses the name "output" for its egress port. 

Our example will implement a packet replay program that reads a 
pcap file and then plays back the packets to a virtual ethernet 
interface. We'll use a virtual interface as testing yields strange 
results when the sample program runs on "real" network interfaces in 
some IaaS environments. If you run the program in a controlled 
environment, you should be able to use `eth0` or any other network 
interface without problems.

Create the `veth` pair using the following commands:

```
sudo ip link add veth0 type veth peer name veth1 
sudo ip link set dev veth0 up 
sudo ip link set dev veth1 up 
```

You can find the `replay` program in the `src/program/example/replay` directory. Its contents are shown below:

```lua
module(..., package.seeall)

local app = require("core.app")
local config = require("core.config")
local pcap = require("apps.pcap.pcap")
local raw = require("apps.socket.raw")
local usage = require("program.example.replay.README_inc")

function run (parameters)
   if not (#parameters == 2) then print(usage) main.exit(1) end
   local pcap_file = parameters[1]
   local interface = parameters[2]

   local c = config.new()
   config.app(c, "capture", pcap.PcapReader, pcap_file)
   config.app(c, "playback", raw.RawSocket, interface)

   config.link(c, "capture.output -> playback.rx")

   app.configure(c)
   app.main({duration=1, report = {showlinks=true}})
end
```

An `input.pcap` file is included in the `src/program/example` directory but you can just as well use any other PCAP file.

Open a second terminal window and run `tcpdump` on `veth0`:

```
sudo tcpdump -i veth0
```

From Snabb Switch directory, run the following invocation of our example program:

```
sudo src/snabb example replay src/program/example/input.pcap veth0
```

You should see the following output:

```
link report:
                   5 sent on capture.output -> playback.rx (loss rate: 0%)
```

In your other window, `tcpdump` will capture the outbound packets on `veth0`:

```
tcpdump: WARNING: veth0: no IPv4 address assigned
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on veth0, link-type EN10MB (Ethernet), capture size 65535 bytes
17:45:34.097183 IP 10.0.0.1 > 10.0.0.2: ICMP echo request, id 2320, seq 1, length 64
17:45:34.097228 IP 10.0.0.1 > 10.0.0.2: ICMP echo request, id 2320, seq 2, length 64
17:45:34.097242 IP 10.0.0.1 > 10.0.0.2: ICMP echo request, id 2320, seq 3, length 64
17:45:34.097254 IP 10.0.0.1 > 10.0.0.2: ICMP echo request, id 2320, seq 4, length 64
17:45:34.097268 IP 10.0.0.1 > 10.0.0.2: ICMP echo request, id 2320, seq 5, length 64
^C
5 packets captured
5 packets received by filter
0 packets dropped by kernel
```

Congratulations! You have successfully run your first Snabb Switch program.

The script configures the directed graph using applications included in 
the apps directory of the repository. We can build upon this example by 
writing custom forwarding logic. 

## Your First Snabb App 

Our forwarding logic for the app will be simple (and silly): the app 
will send every other packet on its output port. The odd numbered 
packets will be silently discarded. While this is not useful, the 
purpose is to show the anatomy of a Snabb Switch *app*. 

Snabb apps are required to implement one method: new. The `new` method 
returns an instance of your app. An optional method we'll use is `push`, 
which moves packets from the input to output ports. 

Let's examine the exaple app defined in `src/program/example/spray/sprayer.lua`.

```lua
module(..., package.seeall)

local pcap = require("apps.pcap.pcap")
local link = require("core.link")
local packet = require("core.packet")

Sprayer = {}

function Sprayer:new(arg)
   self.packet_counter = 1
   return setmetatable({}, {__index = Sprayer})
end

function Sprayer:push()
   local i = assert(self.input.input, "input port not found")
   local o = assert(self.output.output, "output port not found")

   while not link.empty(i) and not link.full(o) do
      self:process_packet(i, o)
      self.packet_counter = self.packet_counter + 1
   end
end

function Sprayer:process_packet(i, o)
   local p = link.receive(i)

   -- drop every other packet
   if self.packet_counter % 2 == 0 then
      link.transmit(o, p)
   else
      packet.free(p)
   end
end
```

We'll use the `spray` program defined in src/program/example/spray/spray.lua` to run our example app:

```lua
module(..., package.seeall)

local app = require("core.app")
local config = require("core.config")
local pcap = require("apps.pcap.pcap")
local sprayer = require("program.example.spray.sprayer")
local usage = require("program.example.spray.README_inc")

function run (parameters)
   if not (#parameters == 2) then print(usage) main.exit(1) end
   local input = parameters[1]
   local output = parameters[2]

   local c = config.new()
   config.app(c, "capture", pcap.PcapReader, input)
   config.app(c, "spray_app", sprayer.Sprayer)
   config.app(c, "output_file", pcap.PcapWriter, output)

   config.link(c, "capture.output -> spray_app.input")
   config.link(c, "spray_app.output -> output_file.input")

   app.configure(c)
   app.main({duration=1, report = {showlinks=true}})
end
```

The `snabb` executable must be rebuilt any time you make changes to apps and/or programs. Here is the expected output if you use the provided `input.pcap` file to run the `spray` program:

```
src/snabb example spray src/program/example/input.pcap /tmp/out.cap

link report:
                   5 sent on capture.output -> spray_app.input (loss rate: 0%)
                   2 sent on spray_app.output -> output_file.input (loss rate: 0%)
```

The app sent packets numbered 2 and 4. Packets numbered 1, 3, and 5 are discarded.

## Next Steps

Here are some suggested steps to continue learning about Snabb Switch.

1. Read the pages in the wiki. 
2. Read the source documentation. Start with the 
[README.md](https://github.com/SnabbCo/snabbswitch/blob/master/src/README.md)
in the [src](https://github.com/SnabbCo/snabbswitch/blob/master/src) directory.
3. Read the code for the example apps in [basic_apps.lua](https://github.com/SnabbCo/snabbswitch/blob/master/src/apps/basic/basic_apps.lua).
4. Continue reading the source for other apps in the
[apps](https://github.com/SnabbCo/snabbswitch/tree/master/src/apps) directory.
5. Modify the sprayer.lua program to make decisions based on the contents of
the packet's Layer 3 header.

Don't hesitate to contact the Snabb community on the
[snabb-devel@googlegroups.com](https://groups.google.com/forum/#!forum/snabb-devel)
mailing list.
