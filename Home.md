# Snabb Switch

<a href="http://www.snabb.co"><img align="right" src="http://www.snabb.co/Tiger_snabb_256.png"/></a>
Snabb Switch is an open source [virtualized](http://en.wikipedia.org/wiki/Network_virtualization) Ethernet switch for software-defined cloud networks.

What makes Snabb Switch unique?

- Compact: Compiles to one small standalone user-space executable.
- Simple: Source code that you can read and understand.
- Fast: Built-in "Kernel Bypass" I/O towards hardware and virtual machine Ethernet ports.
- Scriptable: Controlled by Lua ([LuaJIT](http://www.luajit.org/)) from top to bottom.
- Free and Open source: [Apache 2.0 licensed](http://www.apache.org/licenses/LICENSE-2.0.html).

Related projects with different characteristics include [VMware VDS](http://www.vmware.com/products/datacenter-virtualization/vsphere/distributed-switch.html), [Cisco 1000V](http://www.cisco.com/en/US/products/ps9902/index.html), [Nicira NVP](http://nicira.com/en/network-virtualization-platform), [Midokura MidoNet](http://www.midokura.com/midonet/), [Open vSwitch](http://www.openvswitch.org/), [Linux Bridge](http://www.linuxfoundation.org/collaborate/workgroups/networking/bridge), [LINC](https://github.com/FlowForwarding/LINC-Switch), and [VDE](http://vde.sourceforge.net). These projects are each attempting to take over part of the _tremendous_ amount of networking that is now moving from hardware into software. This is an exciting time to be in networking!

## Status

Snabb Switch is a new project and the first release is currently in development.

- [Roadmap](Roadmap) describes the development plans for the foreseeable future.
- [Milestones on Github](https://github.com/SnabbCo/snabbswitch/issues/milestones?direction=asc&page=1&sort=completeness) shows current progress towards the first release.

## Develop

Snabb Switch is written in [LuaIJT](http://www.luajit.org/) and C. We are deliberately pushing the envelope on how much of a production networking stack can be written in a high-level programming language - without compromising on performance. Here's a taste:

- [intel.lua](https://github.com/SnabbCo/snabbswitch/blob/master/src/intel.lua) is an Ethernet controller device driver written in LuaJIT.
- [snabb.h](https://github.com/SnabbCo/snabbswitch/blob/master/src/snabb.h) and [snabb.c](https://github.com/SnabbCo/snabbswitch/blob/master/src/snabb.c) is the C code for binding to Linux.
- [selftest.lua](https://github.com/SnabbCo/snabbswitch/blob/master/src/selftest.lua) initiates hardware self-test.

Sound interesting? Great, join in the [Hacking](Hacking)!

## Community

You are warmly welcome to participate in the Snabb Switch community.

- [snabb.reddit.com](http://snabb.reddit.com/) is the community Reddit for discussing links and ideas.
- [Github Issues](https://github.com/SnabbCo/snabbswitch/issues) are for discussing code. If you have a question then [create an issue](https://github.com/SnabbCo/snabbswitch/issues?milestone=1&state=closed) and you will get an answer.

You are welcome to post questions, suggestions, and relevant links to the Snabb Switch community Reddit [snabb.reddit.com](http://snabb.reddit.com/).

## License

Snabb Switch is free and Open source software licensed under the [Apache 2.0 license](http://www.apache.org/licenses/LICENSE-2.0.html). Contributors keep the copyright ownership of their own work.

## Commercial support

Commercial support for Snabb Switch is available from
[Snabb](http://www.snabb.co/).