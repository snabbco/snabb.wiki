Dear friends!

April has seen our new 200Gbps development server come online, progress on technical features, and new people getting involved in the project.

Collected highlights follow.

## Features & development

### Stateless Tunneling Protocol (STT)

Rahul's implementation of Nicira's [Stateless Tunneling Protocol (STT)](http://tools.ietf.org/html/draft-davie-stt-01)
is able to send and receive in selftest mode now! This is a tunneling
protocol that allows us to send 64KB ethernet packets with
automatic hardware-offloaded segmentation according to MTU.

The next step will be to setup an inter-machine tunnel.

### Snabb Switch: The Book

`make book` now produces [`snabbswitch.pdf`](http://www.kazmier.com/~kaz/snabbswitch.pdf): a typeset copy of the
Snabb Switch source code. This is one small step towards making it
possible for a motivated person to read the whole code base from start
to finish. Much editing and iteration is needed.

Pete has done a beautiful job of typesetting the PDF.

### New hacking opportunities

Looking for something meaty to hack? These ideas are written up with Github issues:

* [Issue #55](https://github.com/SnabbCo/snabbswitch/issues/55): FUSE to emulate Linux kernel networking features
* [Issue #56](https://github.com/SnabbCo/snabbswitch/issues/56): port.lua selftest all of chur's ports simultaneously
* [Issue #57](https://github.com/SnabbCo/snabbswitch/issues/57): OpenStack Quantum backend

More information [on snabb-devel](https://groups.google.com/forum/?fromgroups=#!topic/snabb-devel/xF3EwCTM6lA).

### New Profiler

Mike Pall sent us two experimental LuaJIT profilers: tprof, written in
Lua, and vmprof, written in C. They are both built into Snabb Switch
now, but we haven't really worked out how to use them yet.

If we like them then we could improve them and perhaps help to get
them included in the normal LuaJIT distribution.

## Code Budget

Code budget is being gradually eaten up, but we do still have comfortable headroom.

    Object                 Used         Limit    Utilization   Delta utilization
    Source code size       3,095        10,000   31%           +4%
    Object code            644K         1024K    64%           +6%
    Compile time           0.49s        1.0s     49%           +31%
      incl. LuaJIT + libs  30s          60s      50%           +14%

Notes:

* Mike Pall's profiler is included in compile time and object code size, but not lines of code.
* Makefile and book generation script are now included as source.
* Compile time is now measured on chur.snabb.co.
* STT implementation is not yet merged to mainline and so not yet counted.

## Community & connections

Simon Leinen from SWITCH became the fourth person to commit code to
Snabb Switch (go Simon!). Justin Cormack of
[ljsyscall](http://www.myriabit.com/ljsyscall/) fame has become active
on the mailing list. Leen Besselink has been [describing](https://groups.google.com/forum/?fromgroups=#!topic/snabb-devel/EKYrglN-AYs) how other
current networking projects in the world work.

## Lab and Deployment

### `chur.snabb.co`

The new performance lab server is online now. Hostname: chur.snabb.co.
This has 20 x 10GbE ports and all interested developers get a root
account for Snabb Switch development.

The new [Snabb Lab](https://github.com/SnabbCo/snabbswitch/wiki/Snabb-Lab) wiki page has full details.

### Overview of all hardware

chur.snabb.co can be the center of development action for a while.

arbon.snabb.co and bern.snabb.co will eventually be decommissioned. They have
served the project well as Intel 1G development servers over the past
6 months or so.

SWITCH OpenStack: Our friends at SWITCH have allocated some servers in
their OpenStack lab for experimental use. So they will continue to be
able to experiment with Snabb Switch even after opening up to real
users. Luke keeps in regular contact with them, their office being
next door to his local Starbucks in Zurich.