
# Implementation
## Overview

The current implementation is based on ns3 and ns3-dce, which allows to run Quagga on ns-3 nodes. These simulations allows to compare how the network behaves using an iBGP full mesh, route reflection (RR), or iBGP2. To do so, the user defines the IGP topology of the simulated AS. It also defines the iBGP topology if route reflection is used. An additional router, named nh, inject some eBGP routes inside the AS to a given subset of the border routers (ASBR) according to user's settings. We assume in this implementation that every routers of the simulated AS are both IGP and BGP routers.

## Principle

Each router of the AS runs iBGP2. This daemon discovers the IGP topology by sniffing IGP packet. It establishes a RR-to-RR-client iBGP session toward each IGP neighbors of the router. Hence, BGP route can be redistributed to each of the IGP/iBGP2 neighbor without limitation (contrary to RR hierarchy). iBGP route redistribution is limited by installing BGP filters on these iBGP session. We can thus exactly mimic the iBGP2 route redistribution. To do so, iBGP2 establish a telnet session to Quagga and configures dynamically BGP filters.

## Status

* The current implementation only works over IPv4 network using OSPF. It could be easily extended to support IPv6 networks.
* The sniffer could be extended to support other link-state IGP protocol such as IS-IS.
* The current implementation does not support OSPF areas.
