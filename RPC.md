[Original repo source here (Unix only)](https://github.com/openvcash/vcash-bash-rpc)

vcashrpc is only installed if you are not on Windows, and when using the Cmake build process.

RPC commands are used to communicate with the Vcash daemon while it runs. They can be used to perform all the functions needed without a GUI.  

## Dependencies & Installation
Dependencies: `bash`, `curl`, and [jq](https://stedolan.github.io/jq/).  
Cmake will install `vcashrpc` for you in the same location as `vcashd`, which is usually either `/usr/bin` or `/usr/local/bin`.

## Usage
Run `vcashrpc -help` to see some examples on usage.

The accepted commands can be found in [the docs](https://docs.vcash.info/), or from their [git source.](https://github.com/openvcash/docs.vcash.info)
