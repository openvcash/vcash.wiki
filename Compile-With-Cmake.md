# Table of contents

* [Preamble](#preamble--warning)
* [Start Here](#start-here)
* [Build Flags (optional)](#build-flags)
* [Build Errors](#build-errors)

## Preamble & Warning

**Warning: do not use this if you want a production-safe Vcash.**\
At the moment, the `cmake-test` branch is the only way to build using Cmake, and
this is purely experimental.

There are currently two ways to build the source code:
[CMake](https://cmake.org/) and [Boost.](http://www.boost.org/build/) CMake
relies on the dependencies to be installed system-wide (although direct paths can be passed as args), while Boost requires you
to build and compile dependencies into the
[vcash/deps](https://github.com/openvcash/vcash/tree/master/deps) folder.

**Warning: pre-existing wallet data built with v6 of Berkeley DB is not
backwards compatible with version v5.**

If you build with v5 and have old wallet data that was built with v6, you will
need to delete your [Vcash data folder](Issues#path-to-vcash-data-files), and
recreate your wallet.\
You can import your private keys or recover from your wallet seed, but if you do
not have these then you will not be able to recover the wallet.

If you are sure you want to build with Berkeley DB v5, then use the build flag
`WITH_INCOMPATIBLE_BDB=ON`, which sets the minimum Berkeley DB version to
`5.0.0`, in your `cmake` command.

Arch-based Linux can use the [![AUR PKGBUILD](https://img.shields.io/aur/version/vcash.svg)](https://aur.archlinux.org/packages/vcash/)
Note: It's not running the `cmake-test` branch, so it still builds with the old build script.

## Start Here

1. Install [the dependencies](Dependencies)

   * To their default locations if you're on Windows.
   * Using your package manager if you're on Linux or macOS

2. Install [git](https://git-scm.com/) if you don't already have it (required since Cmake isn't in `master`).
3. Run the following commands (from your terminal/command prompt)...

```
git clone https://github.com/openvcash/vcash.git
cd vcash
git checkout cmake-test
git submodule update --init --recursive
```

4. Run the build commands for your operating system...
   * [Windows](#windows)
   * [Linux & macOS](#linux--macos)

### Windows

After following the steps under [Start Here](#start-here), run the following
from your command prompt...

```
cd path\to\vcash
mkdir build
cd build
cmake -G "Visual Studio 15 2017 Win64" ..
msbuild Vcash.sln /p:Configuration=Release /p:Platform=x64
```

To compile faster, use the `/m:1` flag with `msbuild` command, where `1` is your
cpu core count.

Once done compiling, you should have a `vcash.exe` you can run.

### Linux & macOS

After following the steps under [Start Here](#start-here), run the following
commands from your terminal...

```
cd /path/to/vcash
mkdir build
cd build
cmake ..
make
make install
```

To compile faster, use the `-j$(nproc)` flag with the `make` command, which
requires the
[GNU coreutils.](https://www.gnu.org/software/coreutils/coreutils.html)

After `make install`, you should be able to run `vcashd` and `vcashrpc` from
your terminal.

### Build flags

Use the various build flags when initiating `cmake` to trigger certain options,
or to choose where to install things. A list of some of them
[can be found here.](https://cmake.org/Wiki/CMake_Useful_Variables)

By default, the daemon is built, but not the crawler or database executable.\
If you want either (not required), then use the BUILD_VCASH_X flags below.

**Please note that none of these are required for the build process.**

| Custom Flags            | Linux Example  | macOS Example |                      Windows Example                       |
| :---------------------- | :------------: | :-----------: | :--------------------------------------------------------: |
| `BERKELEYDB_ROOT`       | `/usr/include` | `/usr/local`  | `"C:/Program Files (x86)/Oracle/Berkeley DB 12cR1 6.1.36"` |
| `WITH_INCOMPATIBLE_BDB` |      `ON`      |     `OFF`     |                           `OFF`                            |
| `BUILD_VCASH_DAEMON`    |      `ON`      |     `ON`      |                            `ON`                            |
| `BUILD_VCASH_CRAWLER`   |     `OFF`      |     `OFF`     |                           `OFF`                            |
| `BUILD_VCASH_DATABASE`  |     `OFF`      |     `OFF`     |                           `OFF`                            |

If you have trouble getting CMake to find
[OpenSSL](https://cmake.org/cmake/help/latest/module/FindOpenSSL.html),
[Boost](https://cmake.org/cmake/help/latest/module/FindBoost.html), or
[Threads](https://cmake.org/cmake/help/latest/module/FindThreads.html)
dependencies, try setting their various path flags.

## Build Errors

### Boost system not found

Set the build flag `BOOST_LIBRARYDIR` to your `lib64-msvc-VERSIONHERE`.

Example for Boost v1.64.0 on Win10:
`BOOST_LIBRARYDIR:PATH=C:/local/boost_1_64_0/lib64-msvc-14.1`

### OpenSSL not found

If CMake is not finding the correct version of OpenSSL, then you need to pass
its paths with cmake flags.

**Example for Arch Linux:** `cmake -DOPENSSL_INCLUDE_DIR=/usr/include/openssl-1.0 -DOPENSSL_SSL_LIBRARY=/usr/lib/libssl.so.1.0.0 -DOPENSSL_CRYPTO_LIBRARY=/usr/lib/libcrypto.so.1.0.0`

**Example for OSX:** `cmake -DOPENSSL_ROOT_DIR=/usr/local/opt/openssl CMakeLists.txt`

### Other

|                         Problem                          |                                                        Solution                                                        |
| :------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------: |
| `c++: internal compiler error: Killed (program cc1plus)` | You ran out of RAM during building. Increase your swap partition or add more RAM to your system -- 1GB minimum needed. |
|                   `msbuild not found`                    |                            Add the path to your `MSBuild.exe` to your environment variables                            |
