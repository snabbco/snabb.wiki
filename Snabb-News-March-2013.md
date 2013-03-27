Dear friends!

Snabb News is a monthly summary of the project in classic "Luke braindump" format.

I have previously written these privately to a few friends but now we are well beyond the point where I should share them with everybody. So here we begin on Github.

Feedback on the [snabb-devel](https://groups.google.com/d/forum/snabb-devel) mailing list is always welcome! You can send mail to [snabb-devel@googlegroups.com](mailto:snabb-devel@googlegroups.com) without being a subscriber. You can also subscribe by sending a mail to [snabb-devel+subscribe@googlegroups.com](mailto:snabb-devel+subscribe@googlegroups.com).

# Snabb Switch Project: Recap!

Snabb Switch is an open source project to create the most powerful packet-networking software for standard hardware that the world has ever seen :-).

The inspirations are projects like Linux, Emacs, Apache, and Mozilla. These are all projects that have been developed in a very open and inclusive way and become used on a massive scale. 

Commercial applications are going to be important so that people can work with Snabb Switch on a daily basis. I would love to see a little Snabb Switch industry grow so that people can get jobs, sell services, and create startups based on the Snabb Switch code. Linux is a huge inspiration here. One small step at a time, though!

There is one company active in the area right now which is my own Snabb GmbH here in Switzerland. This is a "small fish" service company -- me selling networking software consulting and using the proceeds to work on Snabb Switch. I look forward to counting more companies in the Snabb Switch industry :-)

I have been in contact with a lot of interesting people in interesting companies. I will start steering these discussions onto the snabb-devel mailing list.

# Spotlight: 200Gbps Snabb Lab coming

We are awaiting delivery of a 3U Supermicro server with 20 x 10GbE Ethernet ports! This will be shared by all Snabb Switch hackers on the internet as a reference hardware platform. See the [mailing list discussion](https://groups.google.com/forum/?fromgroups=#!topic/snabb-devel/vUd2DZZ-ctw) for more details.

Heartfelt thanks to [Silicom](http://www.silicom-usa.com/) for supporting our work with a discount on their [network cards](http://www.silicom-usa.com/Networking_Adapters/PE210G2SPi9A-Dual_Port_Fiber_10_Gigabit_Ethernet_PCI_Express_Server_Adapter_Intel_based_49).

# Application areas

## Network Virtualization: Goal

Network virtualization is foremost in my mind. That is, solving networking for projects like OpenStack. Hypervisors are going to pick up heaps of new networking functionality over the coming years. I've love for us to be a part of the action -- for example as an OpenStack Quantum backend and open-source alternative to products like Nicira NVP. I warmly welcome all efforts to help bring us in this direction, including wild braindump discussions!

## OpenFlow: On the radar

OpenFlow is a hot topic. Today there is no OpenFlow in Snabb Switch and I think that's fine. OpenFlow is genuinely exciting for physical networking and you really can solve a lot of interesting problems with its flexible control plane. Snabb Switch has complementary niches where OpenFlow doesn't fit: virtual (hypervisor) networking that's fundamentally software, and all applications that benefit from a custom CPU-based traffic plane instead of the fixed OpenFlow ASIC.

In the future we could put an OpenFlow interface on Snabb Switch. We could also write a driver for (say) the Broadcom Trident+ chip and run Snabb Switch on hardware like a PICA8. We only need to find a good reason to do so :-)

## Starter kit with lab included: In the background

This is a feel-good idea: to help creative and capable people in network service providers write a few hundred lines of Lua and buy a few servers to solve their problems instead of always having to pay out millions of dollars to big vendors. The Snabb Lab will let people remotely develop networking products using N x 10G interfaces without any up-front investment. Could be that cool new products and companies start out in this way. That would be wonderful!

More crazy ideas welcome, always :-)

# Lab & Deployment

## 1G Lab

arbon.snabb.co and bern.snabb.co and Hetzner.de servers with Intel 82574L NICs for development. Everybody is welcome to use them. Just shoot me a note and I'll create an account for you.

## Performance Lab

On the way! Server with 20 x 10GbE ports that everybody interested will be welcome to hack Snabb Switch on. Likely to become a reference hardware platform for development purposes.

## SWITCH OpenStack

Our great friends at [SWITCH](http://www.switch.ch/) are generously letting us run software on their OpenStack cluster as a Proof-of-Concept. This has worked well for developing 10G support. They are running some real user workloads there right now so it's not entirely a Snabb Switch playground :-). Likely that in the near future we can look at OpenStack Quantum together with them.

# Code status update

## Technical features

The `snabbswitch` executable currently runs a software/hardware self-test and then terminates. I know, this is not very exciting yet!

### Ethernet I/O

Currently we support these Ethernet I/O interfaces:

* Intel 82599 10G NIC - common on PCI cards
* Intel 82571  1G NIC - common on PCI cards (thanks Pete!)
* Intel 82574L 1G NIC - common on motherboards
* Linux/KVM vhost_net - interface from Snabb Switch to host kernel

and we conspicuously lack these will-be-valuable interfaces:

* Direct virtio_net connection to KVM guests.
* Direct connection to Xen guests.

### I/O API

The I/O API is undergoing some change. Support for multiple TX/RX queues should be added and then all backends should be updated to have the same I/O and share common selftest code etc.

### Forwarding engine

Forwarding engine: prototyped only. We should merge Rahul's example onto the mainline and use that as the basis for evolving a production one.

### Performance work

Experiments ahead when we have the new server! I myself want to know absolute max TX and TX+RX that we can do (a) with a single Xeon core and (b) with the whole machine. Going to take some interating and advanced hardware profiling :-)

## Code budget

Forgive me, I'm a Forth hacker at heart. I love the effect that resource constraints have on programs.

Here is the technical budget that I have in my mind:

```
Object                                  Used         Limit    Utilization
Source code size                   2,724 LOC    10,000 LOC            27%
Object code (static executable)      576 KB       1024 KB             58%
Compile time                        0.18 sec         1 sec            18%
  incl. LuaJIT + libs                 22 sec        60 sec            36%
```

# Fluffy metrics

* 51 people have starred the repository on Github.
* 3 people have pushed code to the Git repo (me, Rahul, Pete).
* 14 people are subscribed to http://snabb.reddit.com/
* 9 people are subscribed to snabb-devel & unknown number read via the web.
* 356 people are being spammed by me about Snabb Switch on Twitter :-)