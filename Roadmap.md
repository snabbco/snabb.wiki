Snabb Switch is a new project has not yet made its first release.

The Roadmap below describes plans for the first releases and future developments. This is a living document that will be updated in response to the actual needs of early users.

### Hypervisor Switch: [Now in development](https://github.com/SnabbCo/snabbswitch/issues/milestones?direction=asc&page=1&sort=completeness)

This is the planned feature set for the first Snabb Switch release: Switched ethernet connectivity between virtual machines and physical hosts. Compatible with Linux host, KVM hypervisor, Intel Ethernet controllers.

* Ethernet switch forwarding engine with 10 million packets per second (100 nanoseconds per packet) single-core performance.
* Linux host support.
* KVM hypervisor support.
* Intel Ethernet controller support including [STT](http://www.reddit.com/r/snabb/comments/15f10h/draftdaviestt01_a_stateless_transport_tunneling/) acceleration.
* Operation and Maintenance (O&M) facilities.
* Documentation: User manual, Developer manual, Performance report.

### Cloud Switch: Now being planned

Connect VMs together into one logical (virtual) distributed network spanning multiple data centers.

* Logical (virtual) network topology description language.
* Layer2-on-Layer3 overlay network based on STT/VXLAN.
* Integration with one or more Cloud networking stacks: [libvirt](http://libvirt.org), [OpenStack](http://www.openstack.org/), [Eucalyptus](http://www.eucalyptus.com/), [OpenNebula](http://www.opennebula.com/), ...

### Advanced Switching: Future work

* [Link aggregation](http://en.wikipedia.org/wiki/Link_aggregation).
* Packet filtering and access control.
* Bandwidth metering, traffic shaping, and Quality-of-Service control.

### Expanded compatibility: Future work

* Hypervisor support: [Xen](http://www.xen.org), [VMware](http://www.vmware.com/), [VirtualBox](http://www.virtualbox.org/), [HyperV](http://en.wikipedia.org/wiki/Hyper-V).
* Host OS support: Windows, FreeBSD, SmartOS, MacOSX.
* Hardware support: Intel Folsum switching ASIC, Broadcom NIC.

## Support

Do you want to stimulate progress on the Snabb Switch roadmap? Contact [Snabb](http://www.snabb.co/) to see how you can help.