# Snabb Switch

<a href="http://www.snabb.co"><img align="right" src="http://www.snabb.co/Tiger_snabb_256.png"/></a>
Snabb Switch is a modern user-space ethernet networking stack for production use:

* Small: 10K lines of [LuaJIT](http://www.luajit.org/) code for a 1MB stand-alone executable.
* Efficient: [Kernel-bypass 10G Ethernet device drivers](https://github.com/SnabbCo/snabbswitch/blob/master/src/intel10g.lua) plus [Linux/KVM vhost networking](http://blog.vmsplice.net/2011/09/qemu-internals-vhost-architecture.html).
* Extensible: Imagine redesigning Cisco IOS in the style of Emacs.

We are building a [Network Virtualization](http://en.wikipedia.org/wiki/Network_virtualization) solution as part of Snabb Switch:

* [Overlay networks](http://en.wikipedia.org/wiki/Overlay_network) based on [STT tunnels](https://datatracker.ietf.org/doc/draft-davie-stt/).
* Network topology defined by simple Lua scripts.
* Integration with [OpenStack Neutron Networking](https://wiki.openstack.org/wiki/Neutron).

Snabb Switch is also suitable as the foundation for building network appliances such as firewalls and routers. You are welcome to build both free and commercial products with Snabb Switch under the terms of the Apache License 2.0.

## Get started

You can run Snabb Switch on your own machine or via SSH to our 200Gbps [[Snabb Lab]].

```shell
$ git clone --recursive git@github.com:SnabbCo/snabbswitch.git
$ cd snabbswitch; make              # Builds LuaJIT in under 1 minute and snabbswitch in under 1 second
$ sudo src/snabbswitch -l selftest  # Run builtin test routines on the available hardware
```

Follow the project by sending mail to [snabb-devel+subscribe@googlegroups.com](mailto:snabb-devel+subscribe@googlegroups.com).

## Status

We are right now developing our first release. I/O is mostly already there and the rest is mostly not. See [[Roadmap]] and [[Snabb News May 2013]].

## Community

The Snabb Switch community is friendly and open. You don't have to be a networking expert to participate.

- [snabb-devel mailing list](https://groups.google.com/d/forum/snabb-devel) on Google Groups for general technical discussions. You can subscribe by sending mail to [snabb-devel+subscribe@googlegroups.com](mailto:snabb-devel+subscribe@googlegroups.com).
- [snabb.reddit.com](http://snabb.reddit.com/) is the community Reddit for collecting relevant links.
- [Github Issues](https://github.com/SnabbCo/snabbswitch/issues) are for discussing code. If you have a question then [create an issue](https://github.com/SnabbCo/snabbswitch/issues?milestone=1&state=closed) and you will get an answer.

And you can find more background information around the internet:

- [Luke's quick project introduction](https://cast.switch.ch/vod/channels/2i5k459xe3) video from the Swiss OpenStack UserGroup (8 minutes).
- [Luke's discussion at eduPERT](https://cast.switch.ch/vod/clips/26uo9i576i/) about x86 networking performance (27 minutes).
- [Luke Gorrie's blog](http://blog.lukego.com/) is focused on Snabb Switch development.

## License

Snabb Switch is free and Open source software licensed under the [Apache 2.0 license](http://www.apache.org/licenses/LICENSE-2.0.html). Contributors keep ownership of their own work.

## Commercial support

Want professional help to build a product on Snabb Switch? Contact [snabb.co](http://snabb.co/) or the community on the [snabb-devel@googlegroups.com](mailto:snabb-devel@googlegroups.com) mailing list.