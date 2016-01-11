
# What about IGP areas?

Basically, when areas are used, a packet should never transit more than once in a given area. Thus, guaranteeing that the routing is loop-free in each area is sufficient to prove that the overall routing is loop-free. Consider a given area. To make iBGP2 works in this context, iBGP2 simply has to consider that inter-area router (ABR or L1-L2 routers) as we considered ASBR so far. Each area could be seen as a single AS where next-hops are inter-area router + all the BGP next-hops connected to this area. Each of them use a local optimal BGP routing.