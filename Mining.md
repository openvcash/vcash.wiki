# Info

* Vcash uses `Blake-256 8-rounds` for its hashing algorithm.
* CPU mining isn't considered viable any more.
* Solo mining isn't considered viable any more.

# Pools

A mining pool is a collection of miners who pool their efforts in order to get
more consistent rewards, as apposed to mining alone.

If you want to run your own pool, read [Running a Pool.](Running-A-Pool)

## List of public pools

|                  Name                  | Fee |                  Notes                   |
| :------------------------------------: | :-: | :--------------------------------------: |
| [Vcash Pool](https://pool.vcash.info/) | 1%  | Use the format `vcashAddress.workerName` |

If any pools are missing, please contact a dev [on Gitter.](https://gitter.im/openvcash/vcash?utm_source=share-link&utm_medium=link&utm_campaign=share-link)

## Mining Software

Recommended Software

|                           Miner                            | Hardware |                                                        Notes                                                         |
| :--------------------------------------------------------: | :------: | :------------------------------------------------------------------------------------------------------------------: |
|       [Ccminer](https://github.com/tpruvot/ccminer)        |  Nvidia  |                                               Algo flag: `-a vanilla`                                                |
|       [Sgminer](https://github.com/nicehash/sgminer)       |   AMD    |        Algo flag: `-k vanilla` - [guide](https://steemit.com/mining/@cryptomkd/how-to-mine-vcash-xvc-on-pool)        |
| [Cgminer](https://github.com/ckolivas/cgminer/tree/v3.7.2) |   AMD    | AMD support removed after version `3.7.2` - [download here](https://github.com/ckolivas/cgminer/releases/tag/v3.7.2) |

Old/untested mining software, listed purely for informative purposes

|                                  Miner                                  |       Hardware       |
| :---------------------------------------------------------------------: | :------------------: |
|       [Cpuminer-multi](https://github.com/tpruvot/cpuminer-multi)       |         CPU          |
|                 [Reaper](https://github.com/p2k/reaper)                 | AMD, Nvidia, and CPU |
| [FPGA-Blakecoin-Miner](https://github.com/kramble/FPGA-Blakecoin-Miner) |         FPGA         |

**For mining on FPGA, there is
[some discussion here](https://forum.vcash.info/d/67-mining-with-ztex-cairnsmore-cm1-fpga)**

# Solo-Mining

Solo-miners must also run a local/private pool for solo-mining, so follow the same steps to setting up a pool, but don't make it public to others.
