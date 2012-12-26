# Snabb Switch Roadmap

### Current Status

The Snabb Switch project has not yet made its first release. This Roadmap describes the plans for the initial releases. This is a living document and will be updated in response to the actual needs of early users.

### Release 1: Hypervisor Switch

Switched ethernet connectivity between virtual machines and physical hosts. Compatible with Linux host, KVM hypervisor, Intel Ethernet controllers.

Features:

* Optimized Ethernet forwarding engine.
* Linux host support.
* KVM hypervisor support.
* Intel Ethernet controller support including [STT](http://www.reddit.com/r/snabb/comments/15f10h/draftdaviestt01_a_stateless_transport_tunneling/) acceleration.
* Operation and Maintenance (O&M) facilities.
* Documentation: User manual, Developer manual, Performance report.

Status: [In progress](https://github.com/SnabbCo/snabbswitch/issues/milestones?direction=asc&page=1&sort=completeness).

### Release 2: Cloud Switch

Connect VMs together into one logical (virtual) network spanning multiple data centers.

Features:

* Logical (virtual) network topology description language.
* Layer2-on-Layer3 overlay network based on STT/VXLAN.
* Integration with one or more Cloud networking stacks: libvirt, OpenStack, Eucalyptus, OpenNebula, ...

Status: Planning.
