---
title: Building Sonic-DE
description: Fetch and build every Sonic-DE repository from source with sonicde-builder.
---

# Building Sonic-DE

Sonic-DE is built with [sonicde-builder](https://github.com/Sonic-DE/sonicde-builder), a
Python and CMake superbuild that fetches every active Sonic-DE repository and builds them in
dependency order.

## Requirements

- Python 3 with PyYAML (`pip install pyyaml`).
- A working Qt 6 from your operating system. The builder deliberately doesn't fetch or build Qt.
- CMake 3.28 or newer.
- The system packages listed by `./install-deps` (see [Dependencies](dependencies.md)).

## Fetch the sources

Clone sonicde-builder, then fetch every active repository:

```sh
./fetch-all
```

To fetch a single repository, without its dependencies:

```sh
./fetch sonic-browser-integration
```

Both commands accept `--dry-run` to show what they would do. Existing checkouts keep their
branch, index and working tree.

## Build

```sh
./build-all
```

Packages are built for the system prefix (`/usr` by default; change it with `--prefix PATH`)
and installed privately into `state/install-stage`, where later packages find them. Nothing is
installed on the live system during the build.

Useful options:

| Option | Meaning |
| --- | --- |
| `--parallel N`, `-j N` | Maximum concurrent compiler jobs inside one package |
| `--verbose`, `-v` | Verbose build output |
| `--clean-first` | Clean before building |
| `--install` | Install to the system after the full build succeeds |

## FreeBSD and GhostBSD

The builder builds Sonic-DE on FreeBSD and FreeBSD-based systems such as GhostBSD; it has been
built on GhostBSD 26.3 (FreeBSD 15.1) with Qt 6.11. It works out what it's running on, so the
commands are the same as on Linux, with these differences:

- Packages are built for `/usr/local`, as FreeBSD's own packages are.
- Install the build tools with `pkg install py312-pyyaml cmake-core ninja llvm21`. The builder
  uses Ninja, and finds libclang in `/usr/local/llvm21`.
- `./install-deps` prints the FreeBSD package names to install.
- Packages that need Linux-only parts are left out: Thunderbolt, Bluetooth and ModemManager
  support (sonic-thunderbolt, sonic-frameworks-bluetooth, sonic-bluetooth-runtime and
  sonic-frameworks-modemmanager). The network applet and the mobile interface build without
  mobile broadband.
- Sonic-DE's Frameworks install the same library names as FreeBSD's `kf6-*` packages, so don't
  have those installed alongside.

After installing, turn on the network and firewall services; see
[Networking on FreeBSD](../user/administration/freebsd-networking.md) and
[Firewall](../user/settings/firewall.md#freebsd).

## Leaving Night Light out of SonicWin

SonicWin (`sonic-win`) builds Night Light, with its `org.kde.KWin.NightLight` D-Bus
interface, when the CMake option `KWIN_BUILD_NIGHTLIGHT` is on, which is the default. It
then needs `KNightTime` from `sonic-night-light`.

A slimmer system can leave Night Light out by adding `-DKWIN_BUILD_NIGHTLIGHT=OFF` to
`cmake-extra-args` in `config/sonicde/packages/sonicde/sonic-win.yaml`. SonicWin then doesn't
look for `KNightTime`, and the software brightness test, which needs Night Light, isn't run.

## Install

`./build-all --install` deploys only after every package has built. Only the deployment step
asks for elevated rights; configuring and compiling run as your user.

To install the last successful build without rebuilding:

```sh
./install
```
