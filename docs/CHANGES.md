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

## Net effect

- 2.4 GHz: ch1 -> ch11
- Band steering: off -> on
- Test SSID: off on gateway and one node; still on the node without SSH access
- 5 GHz: unchanged (ch52 / 160 MHz)
- Backhaul: mesh-controlled, not fixed. First round looked like a star; a later reboot re-formed a chain (gateway -> node A -> node B). Verify per node with `wlanconfig ath15 list` and `iw dev ath16 link`.
- Client: moved to 5 GHz ch52, ~80-100 Mbps
