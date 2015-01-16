# Snabb Switch

<a href="http://www.snabb.co"><img align="right" src="http://www.snabb.co/Tiger_snabb_256.png"/></a>
Snabb Switch is a toolkit for solving novel problems in networking.
If you are building a new packet-processing network appliance then you can use Snabb
Switch to get the job done more quickly.

Highlights of the software:

* Processes millions of ethernet packets per second per core. Suitable for ISPs.
* Speaks natively to Ethernet hardware, Hypervisors, and the Linux kernel.
* You can program it with [LuaJIT](http://luajit.org/luajit.html)
  extensions to do anything you want.

Snabb Switch is 100% open source and runs as a stand-alone Linux
userspace executable.

## Status

Read all about our first year of development: [[Snabb in 2013]].

## Get started

You can run Snabb Switch on your own machine or via SSH to our 200Gbps [[Snabb Lab]].

```shell
$ git clone --recursive https://github.com/SnabbCo/snabbswitch.git
$ cd snabbswitch; make       # Builds LuaJIT in under 1 minute and snabbswitch in under 1 second
$ cd src; sudo make test     # Run builtin basic tests
```

New users will want to begin their Snabb journey using the [Getting Started Guide](https://github.com/SnabbCo/snabbswitch/wiki/Getting-Started-Guide).

Follow the project by sending mail to [snabb-devel+subscribe@googlegroups.com](mailto:snabb-devel+subscribe@googlegroups.com).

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

## Thanks

Thank you [Silicom](http://www.silicom-usa.com/) for supporting Snabb Switch with discounted network cards.