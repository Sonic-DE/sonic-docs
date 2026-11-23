---
title: Networking on FreeBSD
description: Turn on SonicDE's network service on FreeBSD and GhostBSD, and see how it works with rc.conf, wpa_supplicant and networkmgr.
source_authors: [SonicDE contributors]
license: CC BY-SA 4.0
license_url: https://creativecommons.org/licenses/by-sa/4.0/
checked_against: "sonic-network-manager 00df31566 with its uncommitted FreeBSD service (bsd-daemon/: main.cpp, daemon.cpp, settingsservice.cpp, freebsdbackend.cpp, wifidevice.cpp, rcconf.cpp, CMakeLists.txt, sonic_network_daemon.in); written from the code, not clicked through"
---

# Networking on FreeBSD

FreeBSD has no NetworkManager. On FreeBSD and GhostBSD, SonicDE brings its own network service, the Sonic network daemon, so that the **Networks** widget and the **Wi-Fi & Networking** settings work the same way they do on Linux. [Wi-Fi & Networking](../settings/wifi-networking.md) describes how to use them.

The service runs as root, configures your network with FreeBSD's own tools (`ifconfig`, `dhclient`, `rtsol`, `wpa_supplicant`, `resolvconf`) and leaves your existing configuration in charge of what it already sets up.

## Turning the service on

The service needs the system message bus and polkit. Turn it on and start it as root:

```sh
sysrc dbus_enable="YES"
sysrc sonic_network_daemon_enable="YES"
service sonic_network_daemon start
```

From then on it starts at boot, before the login screen. Your distribution's package may have done this for you.

Without polkit, only root can change network connections. With it, a user at the computer can connect and disconnect, switch Wi-Fi and change their own connections; changing a connection for every user asks for an administrator's password.

## Your existing configuration

The service never takes over what your system already configures. It shows it, and changes it only when you ask.

### rc.conf

Every interface configured in `/etc/rc.conf` (or `rc.conf.local`) appears in the widget as a connection called "*interface* (rc.conf)", for example "vtnet0 (rc.conf)". It is connected while the interface is up and has an address.

When you change such a connection in the settings, SonicDE writes the interface's lines in `rc.conf` with `sysrc`: `ifconfig_<interface>`, `ifconfig_<interface>_ipv6`, `ifconfig_<interface>_alias<n>`, `defaultrouter` and `ipv6_defaultrouter`. Deleting it removes those lines. DNS servers and search domains of an rc.conf connection aren't written, because `rc.conf` has no setting for them.

### wpa_supplicant.conf

Wi-Fi networks listed in `/etc/wpa_supplicant.conf` appear as "*network name* (wpa_supplicant.conf)", and you can connect to them from the widget. SonicDE never edits that file's networks:

- When you change one in the settings, SonicDE saves its own copy of the connection, which replaces the listed one in the widget. The file stays as it was.
- You can't delete one from SonicDE. Remove it with GhostBSD's network tool or by editing the file.

### networkmgr and changes by hand

GhostBSD's `networkmgr` and SonicDE can be installed together. Changes made with `networkmgr`, with `ifconfig`, or by editing `rc.conf` or `wpa_supplicant.conf` appear in the widget straight away.

## Connections SonicDE stores

Connections you create in SonicDE are kept in `/var/db/sonic-network/connections`, readable only by root. The service brings them up itself: when it starts, when you plug in a cable, and when a known Wi-Fi network comes into range. Interfaces that `rc.conf` configures keep their `rc.conf` setup.

A Wi-Fi password you save only for yourself (the default) is kept by your desktop session, not by the service. That network connects only while you're logged in. A password saved for all users is kept by the service and works before anyone logs in.

## Wi-Fi

Each Wi-Fi card is used through its `wlan` interface. If a card has none yet, the service creates one the first time Wi-Fi is used and records it in `rc.conf` (`wlans_<card>`), as FreeBSD's own setup does. It starts `wpa_supplicant` on that interface if it isn't running already.

Turning Wi-Fi off in the widget stops `wpa_supplicant` and takes the Wi-Fi interfaces down.

## Hotspots

**Hotspot** in the widget shares your internet connection over Wi-Fi. On FreeBSD it needs:

- a Wi-Fi card that can act as an access point. `ifconfig wlan0 list caps` shows `HOSTAP` for such cards;
- the `dnsmasq` package, which gives the devices that join their addresses;
- a firewall to share the connection through: SonicDE's ipfw rules, or pf.

While the hotspot runs, the card is an access point and can't be connected to another Wi-Fi network. Its address is 10.42.0.1 unless the hotspot connection sets another one.

With ipfw as your firewall, the hotspot shares your connection through SonicDE's firewall rules, so turn the firewall on in the [Firewall](../settings/firewall.md) settings first. It can't share through ipfw rules of the system's own.

Otherwise the hotspot uses pf. If pf isn't running, SonicDE starts it with only its own rules and stops it again with the last hotspot. If you run pf with your own `/etc/pf.conf`, add these lines to it, so the hotspot's rules can be loaded:

```text
nat-anchor "sonic-network/*"
anchor "sonic-network/*"
```

## Internet connection check

On Linux, NetworkManager can check whether a network really reaches the internet or wants you to log in on a web page first. On FreeBSD this check is off unless an administrator sets it up in `/usr/local/etc/sonic-network-daemon.conf`:

```ini
[connectivity]
uri=http://example.org/check
response=OK
interval=300
```

- `uri`: The web address to fetch. Without it there is no check, and SonicDE treats a network with a default route as connected to the internet.
- `response`: The text the page starts with. If you leave it out, any successful answer counts.
- `interval`: How many seconds between checks, at least 60. The default is 300.

A page that sends you elsewhere, or answers with other text, means you need to log in first. No answer means the network has no internet access. Restart the service after changing the file. The switch for this check in the Wi-Fi & Networking settings is saved in the same file.

## What isn't available on FreeBSD yet

- Connecting VPN, WireGuard, bridge, bond, VLAN and other connection types. You can create and keep them, but only wired and Wi-Fi connections can be connected so far.
- Getting an IPv6 address by DHCPv6. FreeBSD has no DHCPv6 client of its own; automatic IPv6 addresses (router advertisements) work.
- Mobile broadband, which needs ModemManager.

## Logs

The service writes its messages to `/var/log/sonic/sonic-network-daemon.log`; see [Logs](logs.md).
