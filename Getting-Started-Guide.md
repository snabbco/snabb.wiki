## Snabbswitch Getting Started Guide

### Introduction
Welcome to Snabbswitch, a software switch for the NFV world! The purpose of this guide is to prepare end users in compiling and running Snabbswitch for the first time. We'll delve into several aspects of Snabbswitch at a high level prior to implementing a specific network function using the Snabbswitch concept of an app.

### Prequisites
Running the code in this guide requires a recent distribution of Linux. The examples were written on a fresh install of a 64-bit Ubuntu 14.04 distribution on an IaaS virtual machine. There is no requirement for a Snabbswitch-supported 10G NIC for these examples.

### Downloading, Compiling, and Installing Snabbswitch
The following commands clone the snabbswitch repo, compile the software, and install the snabb binary. Note that the output of the command is omitted.

        sudo apt-get update
        sudo apt-get -y install build-essential git
        git clone --recursive https://github.com/SnabbCo/snabbswitch.git
        cd snabbswitch
        git config --global user.name "Your_Name"
        git config --global user.email "Your Email address"
        git checkout 7f2c230ef6a
        make
        sudo cp src/snabb /usr/local/bin/snabb

### Running Snabbswitch
The source tree includes Snabbswitch apps that we'll use for the first example. The two apps are:

1. PcapReader - This app reads packets from a pcap file.
2. RawSocket - This app communicates with network interfaces without a need for a 10G NIC.

These apps will be linked together in a directed graph. The output of PcapReader will be sent to the input of RawSocket. Apps have ports that are usually named "Rx" and "Tx" to denote the input and output direction. In the upcoming example, the RawSocket app follows this convention while the PcapReader app uses "output" for its egress port.

Our example will create a packet replay-type functionality by reading a pcap file and then "spraying" the packets out a virtual ethernet interface. We'll use a virtual interface as testing yields strange results when the sample program runs on "real" network interfaces in some IaaS environments. If you run the program in a controlled environment, you should be able to use eth0 or any other network interface without any problems.

Create the veth pair using the below commands.

    sudo ip link add veth0 type veth peer name veth1
    sudo ip link set dev veth0 up
    sudo ip link set dev veth1 up

Paste the following code into a file named sprayer.lua or download a gist from this [link](https://gist.github.com/jeffbrl/9bc210b245e9868e8b88/download).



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


Place a valid pcap file in the current working directory as sprayer.lua. Alternatively, you can download a pcap file with five ICMPv4 echo request packets from 10.0.0.1 to 10.0.0.2 from [here](https://s3.amazonaws.com/jbl-public/snabbswitch/input.pcap).

Open a second terminal window and run tcpdump on veth0 (sudo tcpdump -i veth0).

Make the script executable using 'chmod +x sprayer.lua'. Run 'sudo ./sprayer.lua'. You should see the following output.

        jeffl@ubuntu:~$ sudo ./sprayer.lua
        link report
        5 sent on capture.output -> sprayer.rx (loss rate: 0%))
        jeffl@ubuntu:~$

In your other window, traceroute will capture the outbound packets on veth0.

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


Congratulations! You have written your first Snabbswitch app.

