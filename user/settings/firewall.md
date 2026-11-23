---
title: Firewall
description: Turn your firewall on, set default policies and add rules for your network connections.
source_authors: [SonicDE contributors]
license: CC BY-SA 4.0
license_url: https://creativecommons.org/licenses/by-sa/4.0/
checked_against: "sonic-firewall ab5c76d (kcm/ui/, kcm/core/rulelistmodel.cpp, loglistmodel.cpp, kcm/backends/netstat/connectionsmodel.cpp, kcm/backends/ufw/ufwclient.cpp, kcm/backends/ufw/helper/helper.cpp, ufwlogreader.cpp, RELEASE-NOTES.md) with its uncommitted FreeBSD backends (kcm/core/bsdfirewall.cpp, kcm/backends/bsd/, kcm/backends/netstat/netstathelper.cpp, services/bsdrc/); written from the code, not clicked through"
---

# Firewall

This module controls your network rules. It works with a firewall already on your system, either `ufw` or `firewalld`. If neither is installed, it asks you to install one. On FreeBSD and GhostBSD it works with the system's own `ipfw` or `pf` instead; see [FreeBSD](#freebsd). **Firewall type** shows which one it's using.

The module works whichever init system your computer uses: systemd, OpenRC, runit, s6, dinit, sysvinit or BSD rc.

## Turning it on

Use the switch at the top of the module to enable or disable the firewall.

With `ufw`, turning the firewall on also sets it to start when the computer starts, and turning it off removes it from start-up again. If that part doesn't work, the firewall is still switched as you asked, and the module tells you so: **The firewall is on, but it could not be set to start automatically**, or **The firewall is off, but it could not be removed from startup**, followed by the reason.

If enabling it fails with a message that Iptables can't initialize after a kernel update, reboot your computer.

## Default policies

**Default Incoming Policy** and **Default Outgoing Policy** decide what happens to connections that no rule matches:

- **Allow:** Allows all connections.
- **Ignore:** Keeps the program waiting until the connection attempt times out, some short time later.
- **Reject:** Produces an immediate "Connection refused" message.

## Rules

The list shows your rules, with their **Action**, **From**, **To**, **IP** and **Logging** columns. Each rule has buttons to edit and remove it.

To add a rule, click **Add Rule…**. A simple rule has:

- **Application** with `ufw`, or **Allow connections for** with `firewalld`: The application or service the rule is for
- **Policy**
- **Direction:** **Incoming** or **Outgoing**

If the policy matches the default for that direction, the dialog points this out, since such a rule changes nothing.

Tick **Advanced** to set the rest:

- **IP Version:** **IPv4** or **IPv6**
- **Source** and **Destination:** An address and port. Empty fields mean any IP address and any port.
- **Protocol** and **Interface**
- **Logging:** **None**, **New Connections** or **All Packets**

## Connections and logs

**View Connections** lists your computer's connections with their **Protocol**, **Local address**, **Foreign address**, **Status**, **PID** and **Program**. This needs the `iproute2` or `net-tools` package; on FreeBSD it uses the system's own `sockstat`.

**View Logs** lists the firewall's log entries with their **From**, **Source port**, **To**, **Destination port**, **Protocol**, **Interface**, **Action**, **Time** and **Date**. With `ufw`, the entries come from the system journal where there is one. Otherwise they're read from the usual log files in `/var/log`, such as `ufw.log`, `kern.log`, `messages` or `syslog`, and on systems without a log service, from the kernel's own message buffer.

In both, **Blacklist Connection** creates a rule from the selected entry.

## FreeBSD

On FreeBSD and GhostBSD, the module manages SonicDE's own set of rules and hands every change to the SonicDE firewall service, which applies it as root. Turn the service on once, as root:

```sh
sysrc sonic_firewall_service_enable="YES"
service sonic_firewall_service start
```

Your distribution's package may have done this for you. Changing rules asks for an administrator's password; viewing the logs doesn't.

The module uses `ipfw` when it's turned on in `rc.conf` (`firewall_enable`), and `pf` when that is (`pf_enable`). If neither is on, it offers `ipfw`.

### ipfw

Turning the firewall on makes SonicDE's rules the ones `ipfw` loads: `rc.conf` gets `firewall_enable="YES"` and `firewall_script` pointing to SonicDE's script in `/usr/local/etc/sonic-firewall/`. The rules themselves are written there too, and changes made by hand are overwritten.

If `ipfw` already runs with the system's own rules, the module says so, and turning the firewall on replaces them. When those were GhostBSD's `workstation` rules, the ports opened in `firewall_myservices` for the addresses in `firewall_allowservices` appear as rules, so they stay open.

Besides your rules, SonicDE's rules always let through what keeps the network working: DHCP replies, IPv6 neighbour discovery, ping and ICMP error messages. A Wi-Fi hotspot started from the [Networks widget](wifi-networking.md) shares your connection through these rules.

### pf

With `pf`, your own `/etc/pf.conf` stays in charge, and SonicDE's rules go into an anchor called `sonicde`. Add these lines at the end of `/etc/pf.conf` and reload `pf` (`service pf reload`), or the module tells you they're missing when you save a change:

```text
anchor "sonicde"
load anchor "sonicde" from "/usr/local/etc/sonic-firewall/pf.anchor"
```

### Differences from Linux

- **Limit:** With `pf`, a limited rule allows six new connections from one address every 30 seconds, as `ufw` does. `ipfw` can't count connections over time, so it allows at most six connections at once from one address.
- **Applications:** The simple rule's application list is the well-known services the module knows, such as Secure Shell or Samba, since FreeBSD has no `ufw` application profiles.
- **Logs:** Rules with logging turned on write to `/var/log/security` with `ipfw`, and to `/var/log/pflog` with `pf`, which SonicDE starts `pflogd` for.
