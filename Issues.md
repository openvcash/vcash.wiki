**This page is for all issues not relating to compiling Vcash**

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
