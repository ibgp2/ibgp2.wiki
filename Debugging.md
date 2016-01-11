This repository also provides a wrapper for `tcpdump` and `telnet`, which could be used for other ns3 projects.

### tcpdump

This is the opportunity for developers to print handled packet in a humain readable fashion. This is especially useful if you enhance or debug the sniffer.

See usage in dce/source/ns-3-dce/myscripts/ns-3-dce-quagga/model/ibgp2d/ibgp2d.cc (Ibgp2d::HandlePacket)

### telnet

Telnet wrapper can be used to configure or to query quagga daemons.

See usage in dce/source/ns-3-dce/myscripts/ns-3-dce-quagga/model/ibgp2d/ibgp2d.cc (Ibgp2d::UpdateIbgpFilters)

In practice, it is used by iBGP2
* to configure dynamically Quagga,
* to evaluate some metrics of interest (memory consumptions, CPU usage, etc.).
