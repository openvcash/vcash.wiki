**This page is for all things not relating to compiling Vcash**

# Path to Vcash data files

| OS      | Path                                  |
| :------ | :------------------------------------ |
| Linux   | `~/.Vcash`                            |
| macOS   | `~/Library/Application Support/Vcash` |
| Windows | `%appdata%\Vcash`                     |

# Wallet Problems

If you get errors when trying to run a fresh install, and you are running an
older wallet (created before version `0.5.0.0`), then it is most likely not a
deterministic wallet. To fix this, first close your wallet GUI/daemon, open your
config.dat, and change the line that says `"deterministic": "1"` to
`"deterministic": "0"`

# "Incentive manager: Wallet is locked"

This means the wallet is trying to stake your coins, but it can't because it's not unlocked.

If you want to let it stake your coins, known as "Proof of Stake", then unlock your wallet. It must be unlocked for PoS to work.

If you don't want to stake coins, then close the wallet, change the line in your `config.dat` that says `"proof-of-stake": "1"` to `"proof-of-stake": "0"`.

# Address not showing on explorer

If the address you're trying to check has never had any coins sent to it, then it will not show up on the explorer.

It should show up once any amount of coins is sent to it.
