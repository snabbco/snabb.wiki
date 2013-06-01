Dear friends!

Snabb News is a monthly summary of activity in the [Snabb Switch](http://snabb.co/snabbswitch/) project.

In May 2013 there has been a lot of hacking, new faces appearing on the mailing list, and we have developed a roadmap for providing Network Virtualization to OpenStack deployments.

## Code

### snabbswitch.pdf

[snabbswitch-31may2013.pdf](http://snabb.co/misc/snabbswitch-31may2013.pdf)
is the Snabb Switch source code formatted as a book (by `make book` in src/). The
typesetting has been lovingly crafted by Pete Kazmier. Currently about
half of the chapters have had a first pass at editing. Take a preview!

Why a book? [Readable programs](http://blog.lukego.com/blog/2012/10/24/readable-programs/) are the hip new thing. Here is an interesting recent blog entry: [Why I'm Trying Literate
Programming](http://shanecelis.github.io/2013/05/20/why-im-trying-literate-programming/)
by Shane Celis.

### Stateless Tunneling Protocol (STT)

[STT support](https://github.com/rahul-mr/snabbswitch/blob/stt/src/stt.lua)
is patiently waiting to be merged onto master. master needs to develop
a compatible `packet` abstraction that can chain multiple buffers
together ("scatter gather") and keep track of offload information
(checksum, TSO). Rahul and Luke are working on this.

### intel10g

Self-test functionality has improved and consequently so has the
[Intel 10G driver](https://github.com/SnabbCo/snabbswitch/blob/master/src/intel10g.lua).
Counter values now show the expected results without unexplained
artifacts. No dropped packets, no byte vs. packet counter mismatches,
etc.

Initial performance is about 10 million packets/second for small
packet "echo" workload (write N packets, read them back, write them
again, loop, reusing buffers in a disciplined way). This packet rate
is fairly steady whether the code runs with one 10G port or with
traffic spread over 20 ports. See [snabb-devel](https://groups.google.com/forum/?fromgroups#!topic/snabb-devel/0EoyHHYDFPI). The same test with large
packets (1500 byte) initially shows 35 Gbps throughput.

Multi-core parallel processing has been [sketched on a branch](https://github.com/SnabbCo/snabbswitch/compare/master...fork) but not debugged.

There is plenty of exciting performance work available to be done:
measuring, profiling, optimizing. Perfect for somebody wanting to make
a reputation for themself :-)

### virtio

Virtio software ethernet I/O is now book-formatted including important background
references.
[virtio.lua](https://github.com/SnabbCo/snabbswitch/blob/master/src/virtio.lua)
is rewritten for clarity. Geoff Cant and Justin Cormack dug into some compilation problems with kernel headers, consequently the dependency on those headers was removed.

These changes are not debugged yet. The are living on the [virtio_edit](https://github.com/SnabbCo/snabbswitch/tree/virtio_edit) branch for now.

Geoff is also working on reducing our dependency on HugeTLB pages.
They don't seem to work well inside Xen guests, and we only really
need them when controlling hardware NICs. See [snabb-devel thread](https://groups.google.com/forum/?fromgroups#!topic/snabb-devel/D1NTQWsrqD8).

### QEMU (KVM) integration

Boy, this is taking a while to get working!

We are having a big [design discussion on qemu-devel](https://groups.google.com/forum/?fromgroups#!topic/snabb-devel/G9XfbzVj2aw) about this. Stefan Hajnoczi generously sketched out in detail how we could add userspace vhost support to QEMU. Julian Stecklina is exploring an interesting idea for implementing whole PCI devices in an external process like Snabb Switch. Hopefully we can settle on a technical design soon.

## Community

John Graham-Cumming explained that CloudFlare are also doing high-performance networking in LuaJIT. They are also sponsoring Mike Pall's work on LuaJIT, which is great. John described a packet-filtering network appliance that they are thinking of building, and Luke was inspired to [sketch a Snabb Switch based design](https://github.com/SnabbCo/snabbswitch/issues/milestones) for consideration.

Geoff Cant is looking at a potential production use for Snabb Switch.

Simon Leinen and the gang at SWITCH.ch now have real users on their
OpenStack deployment. They are creating a separate test environment to
explore OpenStack Networking and the like.

## Network Virtualization and OpenStack

Snabb Switch is on the way to being a production-quality network virtualization system.

Network Virtualization is a genuinely exciting new area in networking.
The cloud computing world has replaced physical machines with virtual
machines and is now working hard on replacing physical networks with
virtual networks. The technical way to do this is still open for debate.

[OpenStack](http://www.openstack.org/) is where the most action is
today. This is an open source cloud computing system that thousands of
people are downloading and installing on their own servers. It's
written in Python by people on the payroll of many different
companies, from major players like Redhat and Rackspace to smaller
fish including Luke who is currently contributing to OpenStack
via [snabb.co](http://snabb.co/) consulting.

### Snabb Switch integration with OpenStack Networking

[OpenStack Networking](http://www.openstack.org/software/openstack-networking/)
defines an [abstract network topology](https://wiki.openstack.org/wiki/Quantum/APIv2-specification)
for virtual machines. This topology is stored in an SQL database.
Python modules called *Plugins* read this configuration and somehow
create the network. There are existing plugins to create the network
using the LinuxBridge, Open vSwitch, OpenFlow/Floodlight, Midokura
MidoNet, Nicira NVP, Cisco appliances, and others. None of these is clearly dominant today.

We need to develop a Snabb Switch plugin and make it the best solution
for some important use case. A tall order!

### Roadmap to the next OpenStack Design Summit

Snabb Switch has a great opportunity to "launch" at the half-yearly [OpenStack Design Summit](http://www.openstack.org/summit/openstack-summit-hong-kong-2013/) coming up in Hong Kong in November. They are expecting 5,000 attendees. There will be a lot of interesting people from the cloud networking world, both open source and commercial. It's a great opportunity to tell people about our project, learn what everybody else is doing, and find ways to cooperate.

The [[Roadmap]] tracks progress towards the goal of having something
cool to show off to the OpenStack crowd.

## Project metrics

Random trackables:

* 73 stars and 10 forks on Github.
* 19 subscribers to [snabb-devel](https://groups.google.com/d/forum/snabb-devel).
* 21 subscribers to [snabb.reddit.com](http://snabb.reddit.com/)

### Code budget

    Object                 Used         Limit    Utilization   Delta utilization
    Source code size       2,975        10,000   30%           -1%
    Object code            644K         1024K    64%           (same)
    Compile time           0.67s        1.0s     67%           +18%
      incl. LuaJIT + libs  31s          60s      52%           +2%

Notes:

* Source code is slightly shorter for the same functionality. Always nice!
* Measurements taken on the `virtio_edit` branch.
* Compile time increase likely due to refactoring the C code into more files.
