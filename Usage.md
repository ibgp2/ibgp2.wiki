## Input files

A complete example is provided in [datasets/article](https://github.com/ibgp2/ibgp2/tree/master/datasets/article/).

The simulator uses the following input files.
- _[`igp.csv`](https://github.com/ibgp2/ibgp2/tree/master/datasets/article/igp.csv):_ each line correspond to an IGP link. It is made of two router names and an unsigned integer corresponding to the OSPF weight set up from the first router to the second router. A OSPF network is built for each IGP link. Note that |u,v| and |v,u| metrics may differ (asymetric link).
- _[`asbr.csv`](https://github.com/ibgp2/ibgp2/tree/master/datasets/article/asbr.csv):_ each line contains a router name which acts as an ASBR. It means that an eBGP session will be configured between the external router `nh` and this router.
- _[`ibgp.csv`](https://github.com/ibgp2/ibgp2/tree/master/datasets/article/ibgp.csv):_ each line defines an iBGP session (UP: client-to-RR session, OVER: standard iBGP session, DOWN: RR-to-client-session). Note that in terms of BGP configuration file, UP and OVER are equivalent.
- _[`prefix4.csv`](https://github.com/ibgp2/ibgp2/blob/master/datasets/article/prefixes_all/prefix4.csv):_ each line contains an ASBR name (see [asbr.csv](https://github.com/ibgp2/ibgp2/tree/master/datasets/article/asbr.csv)) and a prefix learned by this ASBR via its eBGP neighbor `nh`. Note that such files could be generated using [this script](https://github.com/ibgp2/ibgp2/blob/master/scripts/make_prefixes_loop.sh).

The simulation time must be enough long to guarantee that BGP has converged.

## Running a simulation

Simulation are launched using the script run.sh, which use the default dataset provided in [`datasets/article`](https://github.com/ibgp2/ibgp2/tree/master/datasets/article).

1. If you want to run the simulation with custom input files, update the begining  `run.sh` consequently. The role and the format of input files is detailed in the previous section.
2. Run `run.sh` from a terminal.
3. Output files (e.g. routers' filesystem) are moved in ̀`$IBGP2_GIT/results/$dataset/$mode`. Example: `/home/johndoe/git/ibgp2/results/article/ibgp2`

## FAQ
### Why did you used a small topology?

Mainly because the simulation time is already quite long. In the paper I evaluate how the network behaves when route equally good in terms of local-pref, as-path, med for every possible subset of ASBR. Unfortunately to evaluate CPU usage, I cannot group all these simulation in a single run, I can only group in a single run the subset of same size. This is why you can see in [`datasets/article/prefix.all`](https://github.com/ibgp2/ibgp2/blob/master/datasets/article/prefixes_all) several csv files. Each `prefix'N'.csv` lists all the subsets of size `N`.

### Why bgpd.conf remains empty at the end of the iBGP2 runs?

Unfortunately, ns3-dce does not yet provide the functions to write the resulting configuration file on the file system, and that is why the bgpd configuration file will remain quite empty at the end of the simulation.
