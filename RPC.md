**vcashrpc** is used to send commands to, and read info from, the Vcash daemon.  

Please note that bash scripts do not work natively on Windows.

# Dependencies & Installation
Dependencies: `bash`, `curl`, and [jq](https://stedolan.github.io/jq/).  
Cmake will install `vcashrpc` for you in the same location as `vcashd`, which is usually either `/usr/bin` or `/usr/local/bin`.

## Usage
Run `sh vcashrpc -help` (or `./vcashrpc -help` if you first `cd` to its location) to see some examples on usage.

All commands can be found in [the docs](https://docs.vcash.info/), or at their [git source.](https://github.com/openvcash/docs.vcash.info)
