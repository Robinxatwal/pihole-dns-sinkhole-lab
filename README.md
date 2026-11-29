# Pi-hole DNS Sinkhole on Ubuntu Server

A network-level ad and tracker blocker built on a headless Ubuntu Server VM, installed and verified from the command line.

## What this is

Pi-hole acts as a DNS server. When a device asks it to resolve a domain on a blocklist, it answers with `0.0.0.0` instead of the real address, so the ad or tracker never loads. This lab covers building the server, installing Pi-hole, confirming it blocks, and managing it through its web dashboard.

## Environment

| Item | Detail |
|---|---|
| Host | Windows laptop running Oracle VirtualBox |
| Guest OS | Ubuntu Server 26.04 LTS (no GUI) |
| VM resources | 2 GB RAM, 25 GB dynamically allocated disk |
| Networking | NAT with port forwarding (host 8080 to guest 80 for the dashboard, host 2222 to guest 22 for SSH) |
| Software | Pi-hole (FTL DNS service, web admin interface, lighttpd) |
| Blocklist | StevenBlack hosts list, 72,526 domains |

## What I did

1. Enabled AMD-V (SVM Mode) in the laptop's UEFI firmware so VirtualBox could run a 64-bit guest.
2. Created the VM and installed Ubuntu Server from the ISO.
3. Updated the system with `apt update && apt upgrade`.
4. Installed Pi-hole using the project's installer script, cloned from GitHub so I could watch its output.
5. Set the dashboard password with `pihole setpassword`.
6. Forwarded ports in VirtualBox so the dashboard is reachable from Windows at `localhost:8080/admin`.
7. Verified blocking from the command line and in the dashboard.

## Verification

Blocking was proven with a before/after test on a domain:

- **Before** adding a deny rule, `nslookup doubleclick.net 127.0.0.1` returned a real address (142.251.46.78).
- After `sudo pihole deny doubleclick.net`, the same lookup returned `0.0.0.0` (and `::` for IPv6).
- Control lookups for `google.com` and `github.com` still resolved to real addresses, so only the listed domain was affected.

The dashboard recorded the activity: 27 total queries, 6 blocked (22.2%), with 72,526 domains on the lists.

Screenshots are in `screenshots/`.

## Key commands

```
sudo pihole status                    # service and blocking state
sudo pihole -g                        # re-download blocklists (gravity)
sudo pihole -q <domain>               # is this domain on a list?
sudo pihole deny <domain>             # add a custom block
sudo pihole allow <domain>            # remove a custom block
sudo systemctl status pihole-FTL      # check the DNS service
```

## What I'd add next

- Switch the VM to a bridged adapter so other devices on the network can use it as their DNS server.
- Give the server a reserved address and set it as the DNS server through the router's DHCP settings.
- Add extra blocklists and a group-based policy for different device types.
- Pair it with a Prometheus and Grafana dashboard for monitoring.

See `troubleshooting-writeup.md` for the problems I ran into and how I resolved them.
