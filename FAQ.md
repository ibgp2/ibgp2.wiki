## FAQ

### What are "fake links" ?

In dce/source/ns-3-dce/myscripts/ns-3-dce-quagga/example/dce-ibgpv2-simu.cc in RR mode, we build some fake links.

When a router `u` establishes a session toward a given IP of a router `v`, `v` might use another interface to contact `u`. In this situation, the session (u, v) is not rejected by quagga because the interfaces mismatch. We could define a loopback interface on each router (reannounced in OSPF) and only use loopback interfaces to setup iBGP session. Unfortunately, I was unable to make it work.

That is why I used a (crappy) word around: I define a fake link between u and v. The corresponding route can be used to establish a direct session between u and v. OSPF is configured to not reannounce this link. Hence the OSPF topology is not impacted by this trick.

However, if somebody is able to define proper loopbacks, it would significantly simplify dce-ibgpv2-simu.cc.

### Why did you used a small topology?

Mainly because the simulation time is already quite long. In the paper I evaluate how the network behaves when route equally good in terms of local-pref, as-path, med for every possible subset of ASBR. Unfortunately to evaluate CPU usage, I cannot group all these simulation in a single run, I can only group in a single run the subset of same size. This is why you can see in datasets/article/prefix.all several csv file. Each prefix`N`.csv lists all the subsets of size `N`.

### Why bgpd.conf remains empty at the end of the iBGP2 runs?

Unfortunately, ns3-dce does not yet provide the functions to write the resulting configuration file on the file system, and that is why the bgpd configuration file will remain quite empty at the end of the simulation.

### What about IGP areas?

Basically, when areas are used, a packet should never transit more than once in a given area. Thus, guaranteeing that the routing is loop-free in each area is sufficient to prove that the overall routing is loop-free. Consider a given area. To make iBGP2 works in this context, iBGP2 simply has to consider that inter-area router (ABR or L1-L2 routers) as we considered ASBR so far. Each area could be seen as a single AS where next-hops are inter-area router + all the BGP next-hops connected to this area. Each of them use a local optimal BGP routing.