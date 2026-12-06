# Changes: what was changed and why

Applied on 2026-12-04 to 2026-12-05 to an AAP321NK gateway + two mesh nodes. Every change is reversible; see [`TROUBLESHOOTING.md`](TROUBLESHOOTING.md) and `scripts/99-rollback.sh`.

> Values like `ath0`, `ath1`, `ath03`, `ath01`, `wifi0`, `wifi1` are examples from the test device. Confirm yours first.

---

## Summary

| # | Change | Scope | Risk |
|---|---|---|---|
| 1 | Enable band steering | Gateway `ssid-steering` | Low |
| 2 | 2.4 GHz channel 1 -> 11 | Gateway `wifi0` | Low |
| 3 | Disable test SSID | Gateway `ath03` | Low |
| 4 | Disable test SSID (live BSS) | Node `ath01` | Low |
| 5 | Keep 5 GHz ch52 / 160 MHz | Gateway + nodes | None (no change) |
| 6 | Keep main SSID and default Nokia SSID | All | None (no change) |
| 7 | No SQM, no MU-MIMO, no TWT | All | None (intentional) |
| 8 | Wi-Fi Calling over IPv6 (proxy NDP + DNS DNAT) | Gateway | Medium |
| 9 | Enable DNS cache (`cachesize 0 -> 1000`) | Gateway `dhcp` | Low |
| 10 | Re-apply saved Wi-Fi config + disable test SSID | Gateway `wireless` | Low |

---

## 1. Band steering

### Why

The test client was connecting on 2.4 GHz even when 5 GHz was much stronger and faster. Nokia ships `ssid-steering` but it was disabled.

### Command

```sh
uci set ssid-steering.global.enable='1'
uci set ssid-steering.global.private_vaps='ath0'
uci set ssid-steering.global.public_vaps='ath1'
uci commit ssid-steering
/etc/init.d/ssid_steering restart
```

`private_vaps` = 2.4 GHz VAP, `public_vaps` = 5 GHz VAP in the test device. Confirm with `uci show wireless`.

### Verify

```sh
ps w | grep -i ssidsteer | grep -v grep
cat /etc/config/ssid-steering
```

Expected: the `ssidsteering` process is running and `private=ath0`, `public=ath1`.

### Rollback

```sh
uci set ssid-steering.global.enable='0'
uci commit ssid-steering
/etc/init.d/ssid_steering stop
```

---

## 2. 2.4 GHz channel 1 -> 11

### Why

The gateway was configured for channel 6 but was actually running on channel 1, and both mesh nodes were also on channel 1. Moving the gateway to 11 gives separation from neighbouring 2.4 GHz networks and from the nodes if the controller keeps them on 1/6.

### Command

```sh
uci set wireless.wifi0.channel='11'
uci set wireless.wifi0.default_channel='11/20'
uci set wireless.wifi0.previous_channel='11/20'
uci commit wireless
wifi reload
```

`wifi reload` takes **60-120 seconds** and reloads all radios. The 5 GHz backhaul drops briefly; SSH may time out and then reconnect.

### Verify

```sh
iw dev ath0 info
```

Expected: `channel 11`, width 20 MHz.

On each node:

```sh
iw dev ath0 info
```

The mesh controller may move nodes to follow the gateway. Check before relying on a staggered plan.

### Rollback

```sh
uci set wireless.wifi0.channel='6'
uci set wireless.wifi0.default_channel='6/20'
uci set wireless.wifi0.previous_channel='6/20'
uci commit wireless
wifi reload
```

---

## 3. Disable the test SSID on the gateway

### Why

A test SSID with a weak password was broadcasting. It was not needed and it adds beacons/airtime and an attack surface.

### Command

```sh
uci set wireless.ath03.disabled='1'
uci commit wireless
wifi reload
```

### Verify

```sh
uci get wireless.ath03.disabled
hostapd_cli -p /var/run/hostapd-wifi0 -i ath03 status
```

Expected: `1` and `state=DISABLED` (or the BSS no longer listed).

### Rollback

```sh
uci set wireless.ath03.disabled='0'
uci commit wireless
wifi reload
```

---

## 4. Disable the test SSID on a node without a full reload

### Why

A full `wifi reload` on a mesh node can drop the backhaul and the whole mesh. Disabling the BSS directly through hostapd avoids that.

### Command

```sh
uci set wireless.ath01.disabled='1'
uci commit wireless
hostapd_cli -p /var/run/hostapd-wifi0 -i ath01 disable
```

### Verify

```sh
hostapd_cli -p /var/run/hostapd-wifi0 -i ath01 status
```

Expected: `state=DISABLED`.

If the socket path is different:

```sh
find /var/run -maxdepth 2 -name "ath01"
```

Then pass that directory to `-p`.

### Rollback

```sh
uci set wireless.ath01.disabled='0'
uci commit wireless
hostapd_cli -p /var/run/hostapd-wifi0 -i ath01 enable
```

> A node without SSH access cannot be changed remotely. In the test device the third node was left with the test SSID enabled because its SSH was intentionally left alone.

---

## 5. 5 GHz kept at ch52 / 160 MHz

### Why

The backhaul negotiated 2x2 HE160 at 864/864 Mbps (node A) and 576/432 Mbps (node B). That is the best available peak throughput, and 160 MHz on ch52 gave the fastest client link (1170/1733 Mbps).

### Decision

No change. Keep it unless DFS radar events cause drops.

### Fallback if DFS is a problem

```sh
uci set wireless.wifi1.channel='149'
uci set wireless.wifi1.htmode='HT80'
uci set wireless.wifi1.default_channel='149/80'
uci set wireless.wifi1.previous_channel='149/80'
uci commit wireless
wifi reload
```

> Changing the 5 GHz channel on the gateway can break the wireless backhaul if the nodes do not follow. Have physical access or a rollback path ready.

---

## 6. Main SSID and default Nokia SSID kept

Per user choice:

- The main SSID stays enabled on both bands.
- The default Nokia SSID (`NOKIA-XXXX-X`) stays enabled on all three devices.
- Only the test SSID was disabled.

If you want to reduce airtime further, disable the default Nokia SSID everywhere once you no longer need it:

```sh
uci set wireless.<default_ssid_vap>.disabled='1'
uci commit wireless
wifi reload
```

---

## 7. Features intentionally left off

### MU-MIMO

Hardware reports only `SU Beamformer` / `SU Beamformee` and `Full Bandwidth UL MU-MIMO`; there is no `MU Beamformer`. The backhaul peer reports `MU capable: No`. Enabling `he_mubfer` / `vhtmubfer` would add sounding overhead without benefit.

### TWT

Supported, but it is a battery/power-saving feature, not a speed feature, and can add latency for always-on clients. Left off.

### SQM / QoS

Bufferbloat was already A+ (idle 42 ms, loaded 41 ms). `nsshtb` was present with rate 0. Adding SQM on top of vendor offload can reduce throughput. No change.

### BSS color

`ap_bss_color_collision_detection='1'` was already on. Left to the driver.

### OFDMA

Already enabled at the radio level by the driver. No per-VAP change needed.

---

## 8. Wi-Fi Calling (VoWiFi) over IPv6

### Why

The phone could associate to Wi-Fi but Wi-Fi Calling did not register. The
carrier ePDG did not answer IKEv2 over IPv4, and the LAN had no global IPv6
address. Nokia's `FORWARD_IPV6_PREFIX` chain also rejected every LAN-to-WAN
global IPv6 packet with `icmp6-policy-fail`.

The working path is IPv6 passthrough: advertise the WAN `/64` on the LAN,
answer upstream NDP with proxy NDP, keep a `/128` return route per client, add
one scoped `ACCEPT` rule to `FORWARD_IPV6_PREFIX`, and redirect client DNS to
the router so it receives DNS64/NAT64 AAAA records.

### Command

```sh
sh scripts/07-vowifi-ipv6-setup.sh
```

The installer is idempotent and starts a procd watchdog. It also hooks the
rules into `/etc/firewall.user`, so a `fw3 reload` does not remove them.

### Verify

```sh
ip6tables -S FORWARD_IPV6_PREFIX | head
ip -6 neigh show proxy
conntrack -L | grep -E 'dport=4500|proto=50'
```

Expected: the prefix `ACCEPT` rule is above the vendor `REJECT`, the phone's
global address is in the proxy table, and the IPsec flow is `[ASSURED]`.

### Rollback

```sh
sh scripts/08-vowifi-ipv6-rollback.sh
```

Full root cause, packet captures, commands and troubleshooting:
[`VOWIFI-IPV6.md`](VOWIFI-IPV6.md).

---

## 9. Post-rollback lag fixes: DNS cache and Wi-Fi config drift

### Why

After the VoWiFi IPv6 setup was applied and then rolled back, every client felt
laggy: slow page start, video buffering and high ping, while a speed test still
showed a healthy WAN. Two independent problems were found.

1. **DNS cache was disabled.** Nokia ships `option cachesize '0'`, so every
   lookup was forwarded upstream. Secure DNS (AdGuard `94.140.14.14` /
   `94.140.15.15`) measured ~105 ms RTT. A page that resolves 20 new domains
   spent ~2 s in DNS alone before the first byte.
2. **The Wi-Fi tuning had drifted after a reboot.** `/etc/config/wireless` was
   regenerated at boot and came back with 2.4 GHz on ch6 (instead of ch11),
   the `SYNCTEST` test SSID enabled, and 5 GHz saved as `HT80` (the live radio
   was still 160 MHz, so a reboot would have halved the channel width).

Neither problem came from leftover VoWiFi scripts, routes or firewall rules:
those were verified gone.

### Command 1 - enable the DNS cache (persistent)

```sh
uci set dhcp.ndk.cachesize='1000'
uci commit dhcp
/etc/init.d/dnsmasq restart
```

### Verify 1

```sh
grep cache-size /var/etc/dnsmasq.conf.ndk        # cache-size=1000
time nslookup example.com 127.0.0.1              # first ~0.10 s
time nslookup example.com 127.0.0.1              # second ~0.01 s
```

Measured here: uncached ~0.09-0.13 s, cached ~0.01 s.

### Rollback 1

```sh
uci set dhcp.ndk.cachesize='0'
uci commit dhcp
/etc/init.d/dnsmasq restart
```

### Command 2 - re-apply the saved Wi-Fi config without a radio reload

```sh
uci set wireless.wifi0.channel='11'
uci set wireless.wifi0.default_channel='11/20'
uci set wireless.wifi0.previous_channel='11/20'
uci set wireless.wifi0.htmode='HT20'
uci set wireless.wifi1.htmode='HT160'
uci set wireless.wifi1.channel='52'
uci set wireless.wifi1.default_channel='52/160'
uci set wireless.wifi1.previous_channel='52/160'
uci set wireless.ath03.disabled='1'
uci commit wireless

# disable the live test BSS without dropping the 5 GHz backhaul
hostapd_cli -p /var/run/hostapd-wifi0 -i ath03 disable
```

### Verify 2

```sh
uci show wireless.wifi0 | grep -E 'channel|htmode'   # channel=11, HT20
uci show wireless.wifi1 | grep -E 'channel|htmode'   # channel=52, HT160
uci show wireless.ath03 | grep disabled              # disabled=1
hostapd_cli -p /var/run/hostapd-wifi0 -i ath03 status  # state=DISABLED
iw dev ath0 info | grep channel                       # still ch6 until reload
```

The saved 2.4 GHz channel only applies on the next `wifi reload` or reboot.
Do **not** run `wifi reload` over the wireless backhaul without a second path
to the gateway.

### Rollback 2

```sh
uci set wireless.wifi0.channel='6'
uci set wireless.wifi0.default_channel='6/20'
uci set wireless.wifi0.previous_channel='6/20'
uci set wireless.wifi1.htmode='HT80'
uci set wireless.wifi1.default_channel='40/80'
uci set wireless.wifi1.previous_channel='52/80'
uci set wireless.ath03.disabled='0'
uci commit wireless
hostapd_cli -p /var/run/hostapd-wifi0 -i ath03 enable
```

### What this does not fix

- **Weak 5 GHz clients.** A tablet at -74 dBm on 160 MHz is usable but slow.
  Move the client or node closer, or fall back to 80 MHz (`ch149/HT80`).
- **Two-hop wireless backhaul.** Gateway -> node A -> node B halves airtime.
  Ethernet backhaul is the real fix.
- **Stale Wi-Fi Calling IKE retries.** A phone retrying a dead IPv4 ePDG shows
  as `UNREPLIED` in `conntrack -L | grep 'dport=500'`. Toggle Wi-Fi Calling or
  reboot the phone to clear it.

---

## 10. VoWiFi: prefix rotation, mesh clients and DNS64 persistence

### Why

After the IPv6 passthrough was working, Wi-Fi Calling still failed after a
while. Three separate regressions were found:

1. **The WAN `/64` rotated.** The ISP replaced the delegated prefix. `radvd`
   still advertised the old prefix, clients kept old addresses, and the
   upstream router could no longer route replies to them.
2. **Phones behind a mesh node were invisible to the neighbour scan.** The
   watchdog built proxy-NDP entries and `/128` return routes from
   `ip -6 neigh show dev br-lan`. A phone associated to a mesh node often
   never appears there, so its global address had no proxy entry and no
   return route; every reply from the ePDG was dropped upstream.
3. **Nokia rewrote the resolver files on the WAN event.** `/etc/dns_resolv_ipv4*.conf`,
   `/etc/resolv.conf`, the secure-DNS file and the global proxy file were
   replaced with the old plain resolver. That resolver does **not** synthesise
   AAAA records, so the phone stopped seeing the ePDG's IPv6/NAT64 address and
   fell back to the dead IPv4 path.

The IPsec tunnel itself was never the problem: once DNS64 was restored, a
full IKEv2 + ESP exchange completed over NAT64.

### What changed in `scripts/07-vowifi-ipv6-setup.sh`

- Prefix detection only accepts a global on-link `/64` (never `fe80::`/ULA),
  and keeps the previous `radvd` config if the prefix is briefly missing.
- Recent-but-stale prefixes are re-advertised with preferred lifetime 0, so
  clients stop using them.
- Proxy NDP and `/128` return routes are built from **both** the neighbour
  table and `conntrack -L -f ipv6` sources in the current prefix.
- On every pass the watchdog re-asserts the upstream DNS64 resolver from
  `/tmp/resolv.conf.auto` (only if that server actually answers
  `ipv4only.arpa` with a `64:ff9b::` address). Vendor files are backed up once
  to `/etc/vowifi-ipv6.dns.bak/`.
- `scripts/08-vowifi-ipv6-rollback.sh` restores those resolver files.

### Commands

```sh
# on the gateway, with the updated scripts
sh scripts/07-vowifi-ipv6-setup.sh

# watch the watchdog adapt to a new prefix / restored DNS64
tail -f /tmp/vowifi-ipv6.log
```

### Verify

```sh
# current prefix and radvd
ip -6 addr show dev eth0 scope global
grep -E 'prefix|AdvPreferredLifetime' /etc/radvd.conf

# mesh client got a proxy entry and return route
ip -6 neigh show proxy
ip -6 route show dev br-lan | grep '/128'

# DNS64 is back
nslookup -type=AAAA ipv4only.arpa 127.0.0.1
nslookup -type=AAAA <EPDG_FQDN> 127.0.0.1

# tunnel is real
conntrack -L -f ipv6 | grep -E 'dport=4500|proto=50'
tcpdump -i eth0 -n 'udp port 500 or udp port 4500 or proto 50'
```

Expected after a phone toggle:

```text
<PHONE_IPV6>.500 > <EPDG_NAT64_IPV6>.500: isakmp: parent_sa ikev2_init[I]
<EPDG_NAT64_IPV6>.500 > <PHONE_IPV6>.500: isakmp: parent_sa ikev2_init[R]
<PHONE_IPV6>.4500 > <EPDG_NAT64_IPV6>.4500: NONESP-encap: isakmp: child_sa ikev2_auth[I]
<EPDG_NAT64_IPV6>.4500 > <PHONE_IPV6>.4500: NONESP-encap: isakmp: child_sa ikev2_auth[R]
<PHONE_IPV6>.4500 > <EPDG_NAT64_IPV6>.4500: UDP-encap: ESP(spi=...)
<EPDG_NAT64_IPV6>.4500 > <PHONE_IPV6>.4500: UDP-encap: ESP(spi=...)
```

`conntrack` must show the UDP 4500 flow without `[UNREPLIED]`. A raw `proto 50`
flow can stay `[UNREPLIED]` when NAT-T is in use; the 4500 flow is the one that
matters.

### Rollback

```sh
sh scripts/08-vowifi-ipv6-rollback.sh
```

The rollback restores the resolver files from `/etc/vowifi-ipv6.dns.bak/` and
restarts `dnsmasq`.

### Trade-off: ad filtering is off while DNS64 is active

Nokia's `dnsmasq` ignores explicit `server=` lines, so the only reliable way
to get DNS64 AAAA answers is to point the router's resolver at the upstream
ISP resolver (`<UPSTREAM_DNS>`). That resolver does not do ad filtering.
Keep this in mind if you also rely on AdGuard/NextDNS filtering: VoWiFi and
DNS-based ad blocking currently share the same resolver.

### What this still does not fix

- **IMS registration / the Wi-Fi Calling icon.** The IPsec tunnel can be up
  and `[ASSURED]` while the phone still shows no icon, because the carrier's
  IMS core can reject the registration. Check the phone's Wi-Fi Calling
  setting, carrier provisioning and the ePDG hostname the phone resolves.
- **Weak 5 GHz / two-hop mesh.** A flapping tunnel is often a radio problem,
  not a routing problem. Ethernet backhaul and a better 5 GHz link are the
  real fixes.
- **Dead IPv4 ePDG.** IPv4 IKEv2 to the carrier ePDG still gets no reply. The
  working path is IPv6/NAT64.

---

## 11. Reboot-proof VoWiFi: ePDG AAAA override and persistence

### Why the icon came back after a reboot

After the ISP outdoor unit (ODU) was rebooted, the WAN `/64` rotated again
(`<OLD_WAN_PREFIX>` -> `<NEW_WAN_PREFIX>`) and the icon disappeared.
Three things were true at the same time:

1. The phone's home ePDG (`epdg.epc.mnc070.mcc405...`) resolves to a
   **native-IPv6** address (`2402:3a80:1060::3/4`). From this ISP the IKE
   exchange gets replies but **ESP never comes back**, so the tunnel cannot
   carry IMS traffic.
2. The upstream CPE's DNS64 started returning **SERVFAIL** for the
   fallback ePDGs (`mnc840/855/856`). Without an AAAA the phone falls back to
   the dead IPv4 ePDG.
3. The phone kept its old DNS answers, so it kept dialling IPv4 even after
   the router was healthy again.

The router side was already self-healing (prefix, proxy NDP, DNS64), but it
could not change which address the phone dialled.

### The fix: pin the ePDG hostname to a working NAT64 address

The NAT64 ePDG (`64:ff9b::312c:befd`, i.e. `49.44.190.253`) works over IPv6.
Pin every Jio ePDG hostname the phone may use to that address with a
`dnsmasq` `address=` record. This also suppresses the dead IPv4 `A` record,
so the phone cannot fall back to IPv4.

Configure it once in `/etc/vowifi-ipv6.conf`:

```sh
EPDG_OVERRIDES='070=64:ff9b::312c:befd;840=64:ff9b::312c:befd;855=64:ff9b::312c:befd;856=64:ff9b::312c:befd;861=64:ff9b::312c:befd;870=64:ff9b::312c:befd'
EPDG_MCC='405'
```

Then re-run the installer:

```sh
sh scripts/07-vowifi-ipv6-setup.sh
```

`scripts/07` writes the override at runtime to two places:

- `/tmp/dnsmasq.ndk.d/zz-vowifi-epdg.conf` — active immediately;
- a managed `# BEGIN vowifi-epdg` block in `/etc/dnsmasq.ndk.conf` — survives
  `dnsmasq` restarts and `fw3 reload`.

The watchdog re-asserts both every 5 s, so a vendor rewrite of the config
does not stick. `dnsmasq` is restarted only when the content changes.

`/etc` is **not** persistent on this device (see below), so `scripts/09`
moves the override into UCI, where it is re-read at boot.

### Verify

```sh
# every hostname the phone may use returns the NAT64 address
for m in 070 840 855 856 861 870; do
  nslookup -type=AAAA epdg.epc.mnc$m.mcc405.pub.3gppnetwork.org 127.0.0.1
done

# the A record is gone (phone cannot fall back to IPv4)
nslookup -type=A epdg.epc.mnc070.mcc405.pub.3gppnetwork.org 127.0.0.1

# override is in persistent UCI and in the generated config
uci show dhcp.ndk | grep address
grep address= /var/etc/dnsmasq.conf.ndk

# tunnel is real
conntrack -L -f ipv6 | grep 'dport=4500'
```

After a phone airplane-mode toggle the tunnel should show `[ASSURED]` on the
UDP 4500 flow and the Wi-Fi Calling icon should appear.

### Other carriers: Vi (Vodafone Idea)

Vi has the same disease as Jio's home ePDG, but the working address is
different. Every Vi ePDG name publishes a **native-IPv6** AAAA in the
`2402:3a80:1060::/...` range, whose ESP never comes back from this ISP:

| MCC | MNCs seen |
|---|---|
| 404 | 011, 013, 015, 020, 027, 030, 043, 046, 060, 084, 086, 088 |
| 405 | 066, 067, 751, 752, 753, 755, 756, 799 |

Their IPv4 (`203.88.5.80/81/84/85`, `203.88.4.88`, `203.88.11.33`) does not
answer either. The **NAT64 form of Vi's own IPv4 does answer**: replaying a
real IKE_SA_INIT to `64:ff9b::cb58:551`, `64:ff9b::cb58:554` and
`64:ff9b::cb58:458` returned a valid `ikev2_init[R]` within milliseconds.
Pinning Vi names to those addresses makes the network path ready.

Never point one carrier's ePDG name at another carrier's ePDG: the IMS
authentication is tied to the SIM's IMSI. Use each carrier's own IPv4 through
NAT64.

The override format accepts an explicit MCC, so both carriers live in one
list:

```sh
EPDG_OVERRIDES='070=64:ff9b::312c:befd;840=64:ff9b::312c:befd;855=64:ff9b::312c:befd;856=64:ff9b::312c:befd;861=64:ff9b::312c:befd;870=64:ff9b::312c:befd;404:020=64:ff9b::cb58:554;404:046=64:ff9b::cb58:458;405:751=64:ff9b::cb58:458'
```

`scripts/07` and `scripts/09` understand both `mnc=addr` (uses `EPDG_MCC`)
and `mcc:mnc=addr`.

To prove a carrier's ePDG is reachable without touching a phone, replay a
captured IKE_SA_INIT at it:

```sh
# grab one IKE_SA_INIT from the WAN
tcpdump -i eth0 -w /tmp/ike.pcap -c 1 'udp port 500'
# send the UDP payload to the NAT64 address and watch for a reply
# (a small UDP client on a laptop works; source port can be anything)
```

A reply means the network path is fine and any remaining failure is on the
phone side (Wi-Fi Calling not enabled for that SIM, or carrier provisioning).

### When the phone never sends a packet

If the router is healthy but a phone still does not register, check whether
the phone even tries:

```sh
tcpdump -i br-lan -n 'udp port 53 or udp port 500 or udp port 4500'
```

Toggle Wi-Fi Calling off/on while this runs. You should see:

1. an `A`/`AAAA` query for `epdg.epc.mnc<mnc>.mcc<mcc>.pub.3gppnetwork.org`;
2. UDP 500 IKE_SA_INIT to the answer, and a reply.

No DNS query at all means the phone's IMS stack is not starting ePDG
discovery. That is not a router problem: the SIM needs Wi-Fi Calling / VoWiFi
provisioning, the per-SIM toggle must be on, and the phone may need a reboot
or a carrier-settings update. Some tablets are Wi-Fi-only and have no VoWiFi
at all.

### When the phone sends IKE to a stale ePDG address (Samsung)

Some Samsung devices cache the ePDG server pool inside `com.sec.epdg` and keep
using it even when DNS returns a different, working address. The router looks
healthy: the FQDN resolves to `64:ff9b::312c:befd`, but the phone keeps sending
`IKE_SA_INIT` to an old address such as `49.44.190.242`, gets no reply, and
retransmits until `ERIS_NO_IKE_SA_INIT_RESPONSE`.

This was reproduced on a Galaxy Tab S9 FE (SM-X516B, CSC INS). The logs showed:

```
[ServerSelection] getEpdgServerIp, currentEpdgIpCounter=-1 reset with cached IP ...
[IKE] initiating IKE_SA ims[8] to 64:ff9b::312c:bef2   # 49.44.190.242
[IKE] giving up after 3 retransmits
[ErisClient] ... error = ERIS_NO_IKE_SA_INIT_RESPONSE
```

A phone reboot did not clear it, because the pool is persisted under
`/data/data/com.sec.epdg`. Carrier config had no static address
(`iwlan.epdg_static_address_string` was empty), so it was purely a stale cache.

Fix (device side, one time):

```sh
adb shell pm clear com.sec.epdg
adb shell am force-stop com.sec.epdg
# Settings -> Connections -> Wi-Fi Calling -> toggle OFF, then ON
```

The same steps are wrapped in `scripts/10-fix-samsung-epdg-cache.sh` (run it on
the PC with `adb`, not on the router).

`pm clear` also turns the Wi-Fi Calling toggle off, so re-enable it. On the next
attempt the log showed `resetEpdgServerIpAddressAndPool, reason=RESET_ALL`,
`Setting epdg server ip address from FQDN`, then:

```
[IKE] initiating IKE_SA ims[1] to 64:ff9b::312c:befd
[IKE] sending packet ... to 64:ff9b::312c:befd[500]
[NONESP-encap] ikev2_auth[I] / [R] on 4500
[ESP] UDP-encap both directions
[PdnController] EpdgEvent onEpdgConnected: apnType=ims connected=true EpdgConnected=true
[ImsRegStateUtil] onRegistered[0]: VoWifi is connected
```

Router-side proof after the fix:

```
# tcpdump -i br-lan 'udp port 500 or udp port 4500'
ikev2_init[I] -> ikev2_init[R]
ikev2_auth[I] -> ikev2_auth[R]
UDP-encap: ESP(spi=...) both ways
# conntrack -L | grep dport=4500
... [ASSURED]
```

The persistent DNS override is unchanged; once the cache holds the correct
address it survives later reboots. If a device is later seen sending IKE to an
unreachable ePDG, repeat the `pm clear` step rather than changing the router.

### Where the state actually lives on this firmware

The important discovery: `/` is an overlayfs whose upper layer is a **tmpfs**
(`upperdir=/tmp/root/upper`). Anything written to `/etc` is RAM and disappears
on reboot. Only these partitions are real flash:

| Mount | Device | Persistent |
|---|---|---|
| `/configs` | ubi15 | yes |
| `/backup` | ubi16 | yes |
| `/logs` | ubi20 | yes |
| `/opt` | ubi22 | yes |
| `/` (and `/etc`, `/tmp`) | overlayfs on tmpfs | no |

The vendor persists only a whitelist of paths from `/configs/overlay`
(`/etc/HB_Config.json` -> `OverlayParams.OverlayPersistentFileList`):
`/etc/config`, `/lib/wifi/wifi_nss_*`, `/home`, `/etc/dropbear`. On boot,
`/usr/exe/link.sh` symlinks each of those back from `/configs/overlay`.

Two vendor boot hooks exist:

| Hook | When | Works here? |
|---|---|---|
| `/configs/mount_post_script.sh` (via `/etc/init.d/startup` -> `/usr/exe/post_script.sh mount` -> `/sbin/saferun`) | S00 | **no** — `saferun` is broken on this build (`/sbin/customer_logset` missing, rc=11/28) |
| `/configs/pre_app_boot.sh` (via `/etc/init.d/commit_image`, plain `sh`) | S99 | yes |

`factory_back_default` only wipes `/configs` when a factory-reset flag is set,
so our files are safe across normal reboots.

### Two-layer persistence (`scripts/09`)

`scripts/09-vowifi-persist.sh` makes the setup reboot-proof in two independent
layers:

1. **ePDG override in UCI.** `/etc/config/dhcp` is a symlink to
   `/configs/overlay/etc/config/dhcp`, so `list address` entries survive.
   `dnsmasq`'s init script expands `dhcp.ndk.address` into `--address=` lines
   while it generates `/var/etc/dnsmasq.conf.ndk` at **S19**. The phone
   therefore gets the NAT64 answer on its first query after a reboot, before
   any watchdog runs. `ndk_rgwstack` resets `cachesize`/`port` but never
   touches `address`.
2. **Payload on `/configs`.** Scripts are copied to `/configs/vowifi/`, and
   `/configs/pre_app_boot.sh` runs `/configs/vowifi/restore.sh` at S99. That
   restores the scripts into `/etc`, re-ensures the UCI list, appends the
   sysctl and `firewall.user` hooks if missing, and starts the watchdog.

### Reboot persistence checklist

| Piece | Where | Survives gateway reboot |
|---|---|---|
| ePDG override | UCI `dhcp.ndk.address` -> `/var/etc/dnsmasq.conf.ndk` at S19 | yes |
| ePDG override (fast path) | `/tmp/dnsmasq.ndk.d/zz-vowifi-epdg.conf` | recreated by watchdog |
| Watchdog scripts | `/configs/vowifi/` -> restored to `/etc` at S99 | yes |
| Watchdog process | procd `/etc/init.d/vowifi-ipv6`, plus direct `sh` fallback | yes |
| Interfaces + ePDG list | `/configs/vowifi/vowifi-ipv6.conf` | yes |
| Resolver (DNS64) | `/etc/dns_resolv_ipv4*.conf`, `/etc/resolv.conf`, secure-DNS files | re-asserted by watchdog |
| radvd prefix | `/etc/radvd.conf` | rewritten by watchdog |
| Firewall prefix rule | `FORWARD_IPV6_PREFIX` via `/etc/firewall.user` | re-added on `fw3 reload` |
| sysctls | `/etc/sysctl.conf` (restored at S99) | yes |

An **ODU reboot** only rotates the prefix; the watchdog follows it within a
few seconds. A **gateway reboot** wipes `/etc` and `/tmp`, but UCI + the S99
hook restore everything automatically.

Verified on hardware after a full gateway reboot (no manual step):

- `uci show dhcp.ndk` still listed all six ePDG addresses, and
  `/var/etc/dnsmasq.conf.ndk` had them as `address=` lines 12-17.
- `/tmp/vowifi-persist.log` showed `sysctl block restored`,
  `firewall.user hook restored`, `watchdog started via procd`,
  `restore complete`.
- Exactly one watchdog and one `ndk_radvd` were running, the new WAN `/64`
  (`<WAN_PREFIX>::/64`) was in `radvd.conf` and in
  `FORWARD_IPV6_PREFIX`, and proxy-NDP entries followed the new prefix.
- All six ePDG names resolved to `64:ff9b::312c:befd`, the `A` record was
  empty, `ipv4only.arpa` returned `64:ff9b::c000:ab` / `64:ff9b::c000:aa`.
- The phone re-registered by itself: UDP 500 and UDP 4500 flows to
  `64:ff9b::312c:befd` came back `[ASSURED]`.

### Verify after a reboot

```sh
uci show dhcp.ndk | grep address            # persistent override
grep address= /var/etc/dnsmasq.conf.ndk     # generated at dnsmasq start
cat /tmp/vowifi-persist.log                 # S99 restore ran
ps w | grep '[v]owifi-ipv6.sh'              # exactly one watchdog
ip -6 neigh show proxy                      # proxy NDP re-added
ip6tables -S FORWARD_IPV6_PREFIX            # prefix rule re-added
conntrack -L -f ipv6 | grep -E 'dport=4500|proto=50'
```

### Rollback

```sh
sh scripts/08-vowifi-ipv6-rollback.sh
```

The rollback removes the UCI `dhcp.ndk.address` entries, restores or removes
`/configs/pre_app_boot.sh` (a vendor copy is kept as `.pre-vowifi`), deletes
`/configs/vowifi`, removes the managed block from `/etc/dnsmasq.ndk.conf` and
the conf-dir file, restores the resolver backups and restarts `dnsmasq`.

---

## Net effect

- 2.4 GHz: ch1 -> ch11
- Band steering: off -> on
- Test SSID: off on gateway and one node; still on the node without SSH access
- 5 GHz: unchanged (ch52 / 160 MHz)
- Backhaul: mesh-controlled, not fixed. First round looked like a star; a later reboot re-formed a chain (gateway -> node A -> node B). Verify per node with `wlanconfig ath15 list` and `iw dev ath16 link`.
- Client: moved to 5 GHz ch52, ~80-100 Mbps
- VoWiFi: registers over IPv6/NAT64 and survives both ODU (prefix rotation) and gateway (tmpfs wipe) reboots; the phone re-establishes the IPsec tunnel by itself
