# Snabbswitch Getting Started Guide 

## Introduction 
Welcome to Snabbswitch, a software switch for the NFV 
world! The purpose of this guide is to prepare end users in compiling 
and running Snabbswitch for the first time. We'll delve into several 
aspects of Snabbswitch at a high level prior to implementing a specific 
network function using the Snabbswitch concept of an app. 

## Prequisites 
Running the code in this guide requires a recent 
distribution of Linux. The examples were written on a fresh install of a 
64-bit Ubuntu 14.04 distribution on an IaaS virtual machine. There is no 
requirement for a Snabbswitch-supported 10G NIC for these examples. 

## Downloading, Compiling, and Installing Snabbswitch 
The following commands clone the snabbswitch repo, compile the software, and
install the luajit and snabb binaries. Note that the output of the
command is omitted. 

```shell
sudo apt-get update 
sudo apt-get -y install build-essential git 
git clone --recursive https://github.com/SnabbCo/snabbswitch.git 
cd  snabbswitch 
git config --global user.name "Your_Name" 
git config  --global user.email "Your Email address" 
git checkout 7f2c230ef6a 
make 
sudo cp src/snabb /usr/local/bin/snabb 
```

## Running Snabbswitch 
The source tree includes Snabbswitch apps that  we'll use for the first
example. The two apps are: 

1. PcapReader - This app reads packets from a pcap file. 
2. RawSocket - This app communicates with network interfaces without a need
for a 10G NIC. 

These apps will be linked together in a directed graph. The output of 
PcapReader will be sent to the input of RawSocket. Apps have ports that 
are usually named "Rx" and "Tx" to denote the input and output 
direction. In the upcoming example, the RawSocket app follows this 
convention while the PcapReader app uses "output" for its egress port. 

Our example will create a packet replay-type functionality by reading a 
pcap file and then "spraying" the packets out a virtual ethernet 
interface. We'll use a virtual interface as testing yields strange 
results when the sample program runs on "real" network interfaces in 
some IaaS environments. If you run the program in a controlled 
environment, you should be able to use eth0 or any other network 
interface without any problems. 

Create the veth pair using the below commands. 

```shell
sudo ip link add veth0 type veth peer name veth1 
sudo ip link set dev veth0 up 
sudo ip link set dev veth1 up 
```

You can find the sprayer source code in the snabbswitch repo in the 
src/apps/sprayer directory. The contents of first_script.lua are shown below. 

```lua
#!/usr/bin/env snabb

local app = require("core.app")
local config = require("core.config")
local pcap = require("apps.pcap.pcap")
local link = require("core.link")
local RawSocket = require("apps.socket.raw")

local c = config.new()
config.app(c, "capture", pcap.PcapReader, "input.pcap")
config.app(c, "sprayer", RawSocket, "veth0")

config.link(c, "capture.output -> sprayer.rx")

app.configure(c)
app.main({duration=1})
```

The input.pcap file is included. Feel free to subsitute your own packet 
capture file. 

Open a second terminal window and run tcpdump on veth0 (sudo tcpdump -i 
veth0). 

Make the script executable using 'chmod +x first_script.lua'. Run 'sudo 
./first_script.lua'. You should see the following output. 

```shell
snabb@ubuntu:~$ sudo ./first_script.lua 
link report 5 sent on capture.output -> sprayer.rx (loss rate: 0%)) 
snabb@ubuntu:~$ 
```

In your other window, traceroute will capture the outbound packets on veth0. 

```shell
root@ubuntu:~# tcpdump -i veth0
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
root@ubuntu:~#
```

Congratulations! You have successfully run your first configuration 
script. 

The script configures the directed graph using applications included in 
the apps directory of the repo. We can build upon this example by 
writing custom forwarding logic. 

## Your First Snabb App 

Our forwarding logic for the app will be simple (and silly): the app 
will send every other packet on its output port. The odd numbered 
packets will be silently discarded. While this is not useful, the 
purpose is to show the components of snabb app. 

Snabb apps are required to implement one method: new. The 'new' method 
returns an instance of your app. An optional method we'll use is 'push', 
which moves packets from the input to output ports. 

Create a snabbswitch/src/apps/sprayer directory, enter the directory, 
and write the following code to sprayer.lua. 

```sprayer.lua
module(..., package.seeall)

local app = require("core.app")
local config = require("core.config")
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
   local iov = p.iovecs[0]

   -- drop every other packet
   if self.packet_counter % 2 == 0 then
      link.transmit(o, p)
   else
      packet.deref(p)
   end
end
```

Create a test_sprayer.lua file in snabbswitch/src/ using the following 
contents. 

```lua 
#!~/snabbswitch/src/snabb

local app = require("core.app")
local config = require("core.config")
local pcap = require("apps.pcap.pcap")
local link = require("core.link")
local packet = require("core.packet")
local sprayer = require("apps.sprayer.sprayer")

local c = config.new()
config.app(c, "capture", pcap.PcapReader, "/tmp/input.pcap")
config.app(c, "spray_app", sprayer.Sprayer)
config.app(c, "output_file", pcap.PcapWriter, "/tmp/output.pcap")

config.link(c, "capture.output -> spray_app.input")
config.link(c, "spray_app.output -> output_file.input")

app.configure(c)
app.main({duration=1})
```

The snabb firmware must be rebuilt any time you make changes to apps.
Referencing the binary in snabbswitch/src in the configuration script 
allows you to do a quick 'make && sudo ./test_sprayer.lua'.

Here is the expected output if you use the provided input.pcap file. 

```shell
snabb@ubuntu:~/snabbswitch/src$ make && sudo ./test_sprayer.lua
LUA       obj/apps/sprayer/sprayer_lua.o
LUA       obj/test_sprayer_lua.o
LINK      snabb
Firmware: 908K snabb
link report
5       sent on capture.output -> spray_app.input       (loss rate: 0%)
2       sent on spray_app.output -> output_file.input   (loss rate: 0%)
snabb@ubuntu:~/snabbswitch/src$
```

The app sent packets packets #2 and 4. Packets #1, 3, and 5 are discarded.

That wraps up our first app. Not too painful, right?

## Next Steps

Here are some suggested steps to continue learning about snabbswitch.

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