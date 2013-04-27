# Snabb Switch

<a href="http://www.snabb.co"><img align="right" src="http://www.snabb.co/Tiger_snabb_256.png"/></a>
Snabb Switch is an open source [virtualized](http://en.wikipedia.org/wiki/Network_virtualization) Ethernet switch for software-defined cloud networks. Snabb Switch is a program that runs on the Hypervisor host and transfers Ethernet packets between virtual and physical machines in a software-defined network topology.

What makes Snabb Switch unique?

- Compact: Just one small easy-to-deploy executable file.
- Simple: Source code that you can read and understand.
- Fast: Integrated "Kernel Bypass" ethernet I/O for both hardware and virtual machines.
- Batteries included: Complete virtual network without requiring a separate orchestration system.
- Scriptable: Controlled by Lua all the way down into the data plane.
- Free and Open source: [Apache 2.0 licensed](http://www.apache.org/licenses/LICENSE-2.0.html).

Related projects with different characteristics include [VMware VDS](http://www.vmware.com/products/datacenter-virtualization/vsphere/distributed-switch.html), [Cisco 1000V](http://www.cisco.com/en/US/products/ps9902/index.html), [Nicira NVP](http://nicira.com/en/network-virtualization-platform), [Midokura MidoNet](http://www.midokura.com/midonet/), [Open vSwitch](http://www.openvswitch.org/), [Linux Bridge](http://www.linuxfoundation.org/collaborate/workgroups/networking/bridge), [LINC](https://github.com/FlowForwarding/LINC-Switch), [VALE](http://info.iet.unipi.it/~luigi/vale/), and [VDE](http://vde.sourceforge.net). These projects are each attempting to take over part of the _tremendous_ amount of networking that is now moving from hardware into software. This is an exciting time to be in networking!

**New: [Lightning introduction to Snabb Switch in 8 minutes](https://cast.switch.ch/vod/channels/2i5k459xe3)** video from the Swiss OpenStack UserGroup. (Scroll down a bit to find the talk.)

## Status

Snabb Switch is a new project and the first release is currently in development.

- [[Snabb News April 2013]]
- [[Snabb News March 2013]]
- [Roadmap](/SnabbCo/snabbswitch/wiki/Roadmap) describes the development plans for the foreseeable future.
- [Milestones on Github](/SnabbCo/snabbswitch/issues/milestones?direction=asc&page=1&sort=completeness) shows current progress towards the first release.

## Develop

Snabb Switch is written in [LuaJIT](http://www.luajit.org/) and C. We are deliberately pushing the envelope on how much of a production networking stack can be written in a high-level programming language - without compromising on performance. Here's a taste:

- [[Device Driver Programming]] is an overview of how the bottom layer of software is written.
- [intel10g.lua](https://github.com/SnabbCo/snabbswitch/blob/master/src/intel10g.lua) is a 10-Gigabit Ethernet controller device driver written in LuaJIT.
- [snabb.h](https://github.com/SnabbCo/snabbswitch/blob/master/src/snabb.h) and [snabb.c](https://github.com/SnabbCo/snabbswitch/blob/master/src/snabb.c) is the C code for binding to Linux.
- [selftest.lua](https://github.com/SnabbCo/snabbswitch/blob/master/src/selftest.lua) initiates hardware self-test.

Sound interesting? Great, join in the [Hacking](/SnabbCo/snabbswitch/wiki/Hacking)!

## Community

You are warmly invited to participate in the Snabb Switch community.

- [snabb-devel mailing list](https://groups.google.com/d/forum/snabb-devel) on Google Groups for general technical discussions. You can subscribe by sending mail to [snabb-devel+subscribe@googlegroups.com](mailto:snabb-devel+subscribe@googlegroups.com).
- [snabb.reddit.com](http://snabb.reddit.com/) is the community Reddit for sharing and collecting links.
- [Github Issues](https://github.com/SnabbCo/snabbswitch/issues) are for discussing code. If you have a question then [create an issue](https://github.com/SnabbCo/snabbswitch/issues?milestone=1&state=closed) and you will get an answer.
- [Lightning introduction to Snabb Switch in 8 minutes](https://cast.switch.ch/vod/channels/2i5k459xe3) video from the Swiss OpenStack UserGroup.
- [Luke Gorrie's blog](http://blog.lukego.com/) is focused on Snabb Switch development.

## License

Snabb Switch is free and Open source software licensed under the [Apache 2.0 license](http://www.apache.org/licenses/LICENSE-2.0.html). Contributors keep ownership of their own work.

## Commercial support

Commercial support for Snabb Switch is available from
[Snabb](http://www.snabb.co/).