This repository also provides:
* [a telnet wrapper](https://github.com/ibgp2/ibgp2/blob/master/dce/source/ns-3-dce/myscripts/ns-3-dce-quagga/model/telnet-wrapper.cc)
* [a tcpdump wrapper](https://github.com/ibgp2/ibgp2/blob/master/dce/source/ns-3-dce/myscripts/ns-3-dce-quagga/model/tcpdump-wrapper.cc)

They could be used for other ns3 projects.

### tcpdump

`tcpdump` wrapper allows developers to print handled packet in a humain readable fashion in ns3 simulations. This is especially useful if you enhance or debug the sniffer.

See example in [ibgp2d.cc, in Ibgp2d::HandlePacket function](https://github.com/ibgp2/ibgp2/blob/master/dce/source/ns-3-dce/myscripts/ns-3-dce-quagga/model/ibgp2d/ibgp2d.cc)

### telnet

`telnet` wrapper can be used to configure or to query quagga daemons.

See usage in [ibgp2d.cc, in Ibgp2d::UpdateIbgpFilters function](https://github.com/ibgp2/ibgp2/blob/master/dce/source/ns-3-dce/myscripts/ns-3-dce-quagga/model/ibgp2d/ibgp2d.cc) and [dce-ibgpv2-simu.cc, in main function](https://github.com/ibgp2/ibgp2/blob/master/dce/source/ns-3-dce/myscripts/ns-3-dce-quagga/example/dce-ibgpv2-simu.cc)

in dce/source/ns-3-dce/myscripts/ns-3-dce-quagga/model/ibgp2d/ibgp2d.cc (Ibgp2d::UpdateIbgpFilters)

In practice, it is used by iBGP2
* to configure dynamically Quagga,
* to evaluate some metrics of interest (memory consumptions, CPU usage, etc.).
