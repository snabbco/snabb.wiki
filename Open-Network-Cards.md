Snabb Switch supports network cards that are **open**.

Open refers to network cards for which the open source community can independently develop "clean room" drivers. That is, drivers that are entirely our own and don't depend on vendor-supplied software or special agreements such as NDAs.

Open network cards are important because they afford developers complete control over the design, maintenance, and support of their applications. Ideally the open source community are provided the same documentation and support as the vendor's in-house software development group.

The key to openness is public documentation. It is not sufficient to publish open source drivers that have been developed using secret documentation: that needs to be released to put independent developers on an equal footing with in-house teams.

For more background see [Choosing NICs to focus on for Snabb Switch](https://groups.google.com/d/msg/snabb-devel/ps0ttV6D6n4/uoSGRaV6CQAJ) mailing list thread.

### Call to action

Users: please reach out to vendors and tell them that this is important for you!

Vendors: please release your documentation so that we can independently develop software for your cards!

### Open card list

This page keeps track of the openness status of various significant network cards on the market: which ones are already open, which ones have a roadmap to openness, which ones the community needs to engage in a dialogue with.

Intel:
- I350 (1G): **open** - [datasheet](http://www.intel.com/content/dam/www/public/us/en/documents/datasheets/ethernet-controller-i350-datasheet.pdf).
- 82599 (10G): **open** - [datasheet](http://www.intel.com/content/dam/www/public/us/en/documents/datasheets/82599-10-gbe-controller-datasheet.pdf).
- XL710 (10G/40G): **open** - [datasheet](http://www.intel.com/content/dam/www/public/us/en/documents/datasheets/xl710-10-40-controller-datasheet.pdf).
- FM10K (100G/...): not open yet, datasheet [anticipated]() with general release of hardware.

Mellanox:
- ConnectX-4 (10G/40G/100G/...): [Programmer's Reference Manual being opened by Mellanox](https://groups.google.com/d/msg/snabb-devel/WcDHkVzFPCs/63k_jihZCwAJ) as of December 2015, documentation release date not announced yet.

Broadcom:
- No known open cards yet.

Solarflare:
- No known open cards yet.

Chelsio:
- No known open cards yet.
