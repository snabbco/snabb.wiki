**Hurray!**

We have made 2013 a wonderful first year for the Snabb project and our quest to help modernize x86 networking!

Can you believe it was only in February that we opened our
[snabb-devel](https://groups.google.com/forum/#!forum/snabb-devel)
mailing list? Since then we have been sinking our teeth into important
industrial problems within Network Functions Virtualization and Software Defined Networking, writing great software, and forming an idyllic
little community of people who want to solve networking problems with
simple open source software.

### Snabb Industry

Snabb is on track to make a big contribution to open source **Network
Functions Virtualization** (NFV) with OpenStack. We are developing a
Neutron driver that combines the performance boost of SR-IOV hardware
with the flexibility of an extensible Virtio software switch. The NFV
solution is engineered to meet the technical demands of Deutsche
Telekom's flagship [TeraStream
project](https://ripe67.ripe.net/archives/video/45/) and it will be
completely open source and "upstream" for the OpenStack community to
use and extend.

[SWITCH](http://www.switch.ch/), the pioneering Swiss ISP, are blazing
the trail of using Snabb to implement new network functions when their
hardware appliances don't support what they need. In their own style
they are realizing the dream of **Software Defined Networking**:
implementing new network services by programming the devices they have
instead of buying new ones.

Independent **professional Snabb developers** are emerging from the ranks
of our open source contributors. Now we have both a body of open
source software and a pool of experienced talent. This combination
makes it possible for companies to start new Snabb projects very
quickly, and for each new project to strengthen the community with
more code, experience, and opportunities for independent developers.

Our work is being watched with keen interest by many other players in
the networking industry, both large and small. We can look forward to
more industrial use of Snabb Switch by service providers, network
equipment vendors, independent developers, system integrators, and
networking startups. We look forward to welcoming these people to the
community as they pop up on the snabb-devel mailing list.

### Software

In 2013 we developed many building blocks and experimental features.
These are putting more and more important problems within our reach.
Here are some highlights of the software we wrote:

* Intel [82599](https://github.com/SnabbCo/snabbswitch/blob/master/src/apps/intel/intel10g.lua) (10G) and [82574L/82571](https://github.com/SnabbCo/snabbswitch/blob/master/src/apps/intel/intel.lua) (1G) ethernet controller device drivers.
* [Stateless Transport Tunneling](https://github.com/rahul-mr/snabbswitch/blob/stt/src/stt.lua) (STT) support with hardware acceleration.
* [Neutron agent/driver](https://bitbucket.org/thisisrmr/neutron/branches/compare/havana-demo2..master#diff) for OpenStack.
* [VFIO](https://github.com/SnabbCo/snabbswitch/commit/59ba7b011aeb2dfa2c3edf0590f429d59766e452) (IOMMU) support for secure userspace device drivers.
* [Multiqueue/SR-IOV hardware switch controller](https://github.com/javierguerragiraldez/snabbswitch/compare/multiqueue-dev) for Intel NICs.
* [KVM vhost_user](https://github.com/virtualopensystems/qemu/compare/6747f6456fd1e5e986b6385ff5d706c79ebd8a32...vhost-user-v3) extension for zero-copy I/O.
* [KVM externalpci](https://github.com/justincormack/externalpci/blob/master/pci.lua) support for creating virtual PCI devices.
* [Linux Vhost architecture](http://blog.vmsplice.net/2011/09/qemu-internals-vhost-architecture.html) I/O support.
* [Portable unix socket](https://github.com/alexandergall/snabbswitch/compare/vpn) I/O support.
* [IPv6 endpoint](https://github.com/SnabbCo/snabbswitch/blob/master/src/apps/ipv6/ipv6.lua) initial code.
* [Load generator](https://github.com/SnabbCo/snabbswitch/tree/master/src/designs/loadgen) for 200+ Mpps per core
* "[App store](http://lukego.tumblr.com/post/52883669176)" framework for mix-and-match network functions.

### Snabb Lab

We created the [Snabb
Lab](https://github.com/SnabbCo/snabbswitch/wiki/Snabb-Lab) with
high-end hardware for open source developers to use. Initially this
was a humble pair of leased servers with 1Gbps NICs for driver
development. Then we added a dual-Xeon with **200Gbps** (20 x 10GbE)
ethernet capacity for performance testing. Now we are setting up a new
development & regression testing server with 1G/10G/40G Ethernet cards
from Intel, Mellanox, Solarflare, and Chelsio. Open source developers
are welcome to ssh to these machines and put them to creative use (that's what they are for!)

### Acknowledgements

Snabb is the combined work of very many people. While it is not possible to
acknowledge every single person, it would be a shame not to try
and name at least a few. In that spirit we are all glad to be working
together with:

* Software developers Alex, Antonios, Geoff, Javier, Julian, Justin, Mike, Nikolay, Pete, Pierre, Rahul, Simon, and Stefan.
* Strategy makers Alessandra, Alex, Axel, Antti, Chase, Chris, Guido, John, Peter, Rainer, Rich, Shevek, Simon, Thomas, Tomislav, and Vish.
* Sage counsellors Ann, Bryan, David, Mårten, and Mitchell.
* Industry players Deutsche Telekom, OpenStack, QEMU, Redhat, SWITCH, Silicom, Tail-f Systems, and Virtual Open Systems.

and especially to the many whose name is not listed above! Together we have made 2013 a wonderful first year for Snabb.

To everybody else who wants to see what the fuss is all about: your New Year's resolution can be to subscribe to [snabb-devel](https://groups.google.com/forum/#!forum/snabb-devel) by sending an empty email to [snabb-devel+subscribe@googlegroups.com](mailto:snabb-devel+subscribe@googlegroups.com).

### Onward

Now let's keep going and growing and make 2014 even better :-)

Sincerely,
[Luke Gorrie](http://www.lukego.com/).