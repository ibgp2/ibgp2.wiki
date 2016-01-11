
### Does iBGP2 works if I use areas?

The current implementation does not yet support areas, but conceptually iBGP2 should remain a tractable approach.

Basically, when areas are used, a packet should never transit more than once in a given area. Thus, guaranteeing that the routing is loop-free in each area is sufficient to prove that the overall routing is loop-free. Consider a given area. To make iBGP2 works in this context, iBGP2 simply has to consider that inter-area router (ABR or L1-L2 routers) as we considered ASBR so far. Each area could be seen as a single AS where next-hops are inter-area router + all the BGP next-hops connected to this area. Each of them use a local optimal BGP routing.

### Can I use another AS topology?

Yes, the whole code is planed to work for any number of routers, excepted the script [`gnuplot.sh`](https://github.com/ibgp2/ibgp2/blob/master/scripts/gnuplot_updates.sh) which is hardcoded. It should not be very important since it is not needed to run the simulator.

### Can I simulate a big AS topology?

Yes but the simulation time may be long. Each run is in practice a bit long. Remember also that [`run.sh`](https://github.com/ibgp2/ibgp2/blob/master/scripts/run.sh) triggers one run per input prefix file.
