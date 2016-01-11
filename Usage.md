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

It performs 3 runs per file stored in `datasets/article/prefix.all`, because the `mode` variable in this script is set to `all`:
1. `fm`: AS configured in iBGP full mesh,
2. `rr`: uses Route Reflectors, according to `ibgp.csv`,
3. `ibgp2`: uses iBGP2.

If you want to perform other run, the simplest approach consists in  the beginning  `run.sh` consequently. Then, run  `run.sh` from a terminal.

Output files (e.g. routers' filesystem) are moved in ̀`$IBGP2_GIT/results/$dataset/$mode` at the end of the simulation.

_Example:_ `/home/johndoe/git/ibgp2/results/article/ibgp2`

## Plotting curves ##

The script `gnuplot_all.sh` plots many curves.

The curves used in the article are:
* `updates.eps`: Number of BGP updates.
* `ram_all_kib_benchmark.eps`: bgpd RAM usage.
* `diversity_benchmark.eps`: BGP route diversity (number of BGP routes toward a given prefix)
* `cv.eps`: BGP convergence time.
* `optimality_benchmark.eps`: The percentage of router choosing their closest egress point.

_Example:_ `[./gnuplot_all.sh](https://github.com/ibgp2/ibgp2/blob/master/scripts/gnuplot_all.sh) article 75`.

The first parameter corresponds to the name of the dataset directory, supposed to be stored in [`$IBGP2_GIT/`datasets/`](https://github.com/ibgp2/ibgp2/tree/master/datasets).

The results related to the `article` topology are stored in [this archive](https://github.com/ibgp2/ibgp2/blob/master/results/article.tgz).

## FAQ

### What do you call optimal egress point(s)?

In our simulations, a simulated AS (AS2) learns BGP routes via eBGP sessions. eBGP routes toward a same prefix are said to be _concurrent_. We focus on routes equally good in terms of weight, local-pref, as path length, and MED. BGP route are thus elected according to their session type (eBGP > iBGP) or to the IGP cost toward their BGP next-hop. The optimal egress point (or next-hop) is the closest one in terms of IGP cost.

### How do I create my own dataset?

1. Create a directory in `$IBGP2_GIT/`datasets/`
2. Inside this directory, define your AS topology in `igp.csv`, `asbr.csv` according to the format specified in the previous section. Note that `ibgp.csv` is only needed if you want to run the simulator using Route Reflection. Such a simulation is triggered by `run.sh` if you define `mode` variable to `rr` or to `all̀ .
3. You can now generate a input prefix files using [this script](https://github.com/ibgp2/ibgp2/blob/master/scripts/make_prefixes_loop.sh).

### Why did you used a small topology?

Mainly because the simulation time is already quite long. Indeed, in the paper, I had to evaluate how the network behaves when route equally good in terms of local-pref, as-path, med for every possible subset of ASBR. Moreover, for each prefix files, I had to perform 3 runs (one when the AS uses a full mesh, another one when it uses iBGP2, and a last one when it use RR).

### Why is there several prefix files?

Unfortunately, to evaluate CPU usage, we couldn't group all these simulations in a single run; we could only group in a single run the subsets of same size. Each of these sizes leads to a prefix file.

This is why you can see in [`datasets/article/prefix.all`](https://github.com/ibgp2/ibgp2/blob/master/datasets/article/prefixes_all) several csv files. Each `prefix'N'.csv` lists all the subsets of size `N`.

### Why bgpd.conf remains empty at the end of the iBGP2 simulation runs?

Unfortunately, ns3-dce does not yet provide the functions to write the resulting configuration file on the file system, and that is why the bgpd configuration file will remain quite empty at the end of the simulation.

To tackle this issue, iBGP2 triggers `write terminal` commands in bgpd which are stored in the output directory (see `*_ibgpv2_bgp.txt` files.)

### How to perform some other measurements?

Basically, you could add at the end of the `main` function of [dce-ibgpv2-simu.cc](https://github.com/ibgp2/ibgp2/blob/master/dce/source/ns-3-dce/myscripts/ns-3-dce-quagga/example/dce-ibgpv2-simu.cc) some additional quagga queries.

Then you could update [gnuplot1_curves.py](https://github.com/ibgp2/ibgp2/blob/master/scripts/gnuplot1_curves.py) (see `process_run`, `parse_bgpd`, `parse_zebra` functions) to handle these additional logs.
