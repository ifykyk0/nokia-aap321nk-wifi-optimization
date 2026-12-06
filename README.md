# Nokia AAP321NK Wi-Fi 6 Optimization

A tested, step-by-step Wi-Fi 6 optimization for the **Nokia AAP321NK** gateway and mesh nodes running OpenWrt 19.07-SNAPSHOT with Qualcomm `qcawifi`.

This repo is a field guide plus a reproducible command set. It focuses on **real commands**, **verification after every step**, and **rollback**.

> **Tested environment:** AAP321NK gateway + two AAP321NK mesh nodes, OpenWrt 19.07-SNAPSHOT (r268), kernel 5.4.213, 2 CPU cores, 430 MB RAM, wireless backhaul.
>
> **Results are environment-specific.** Your channels, interference, clients and ISP will differ.
>
> **Always back up first.** See [`scripts/01-backup.sh`](scripts/01-backup.sh).

---

## What this covers

- Read-only audit: radios, hostapd, stations, backhaul, CPU, WAN, offload, QoS
- Band steering for dual-band clients
- 2.4 GHz channel planning
- 5 GHz channel/width trade-off (160 MHz DFS vs 80 MHz non-DFS)
- Removing unused/test SSIDs without reloading the whole radio
- Roaming: 802.11k (`rrm`), mesh steering, and when not to force 802.11r
- OFDMA, MU-MIMO, BSS color and TWT: what is actually supported
- SQM/QoS: how to test bufferbloat and when to skip SQM
- WAN side: double NAT, MTU, DNS, NSS/ECM offload
- Wi-Fi Calling (VoWiFi) over IPv6: radvd, proxy NDP, Nokia's IPv6 prefix policy, DNS64/NAT64
- Verification and rollback

---

## Results (example environment)

| Item | Before | After |
|---|---|---|
| 2.4 GHz | ch1, HT20, 30 dBm | **ch11, HT20, 30 dBm** |
| 5 GHz | ch52 DFS, 160 MHz, 24 dBm | unchanged (max speed) |
| Band steering | off | **on** (`ssidsteering` running) |
| Test SSID | on (gateway + nodes) | **off on gateway + one node**; third node not SSH-accessible |
| Backhaul | chain: gateway -> node A -> node B | **mesh-controlled**; observed chain again after a node reboot (verify per node) |
| PC Wi-Fi | 2.4 GHz | **5 GHz ch52, 1170/1733 Mbps, -26 dBm** |
| PC Wi-Fi speed | ~24 Mbps default path | **~80-100 Mbps** |
| PC Ethernet | ~20-24 Mbps | ~20-24 Mbps (client USB adapter bottleneck) |
| Bufferbloat | idle 42 ms / loaded 41 ms | unchanged (A+) |
| Wi-Fi Calling | not registering on Wi-Fi | **registers over IPv6 ePDG (IPv6 passthrough)** |
| WAN | ~100 Mbps forwarded, double NAT | unchanged |
| OFDMA | on | on |
| MU-MIMO | UL only | not enabled (peer reports `MU capable: No`) |
| BSS color | collision detection on | on |
| TWT | supported | optional, left off |

> The Ethernet result did **not** improve in this test because the client used a USB Ethernet adapter that negotiated 100 Mbps but delivered only ~24 Mbps. The same backhaul delivered ~80-100 Mbps over Wi-Fi. Always test the client adapter separately before blaming the mesh.

> Second-round LAN throughput tests, topology checks and config-persistence fixes: [`docs/TUNING-ROUND2.md`](docs/TUNING-ROUND2.md).

---

## Topology

The mesh controller chooses the backhaul path. It is not fixed. Two states
were observed on the same hardware:

Star (both nodes direct to the gateway):

```text
                 +-- 5 GHz backhaul --> Node A
Gateway  --------+
                 +-- 5 GHz backhaul --> Node B
```

Chain (after a node reboot, one node re-associated through the other):

```text
Gateway  <-- 5 GHz backhaul -->  Node A  <-- 5 GHz backhaul -->  Node B
```

> Verify the current path with `wlanconfig ath15 list` on the gateway and
> `iw dev ath16 link` on the node. A chain gives the far node roughly half the
> airtime of a star.
>
> Do **not** force a BSSID on a remote node without physical access. If the
> forced parent is unreachable, the node drops off the mesh and you lose
> remote management.

Ethernet backhaul is still recommended when available: it frees airtime and avoids the half-throughput penalty of a wireless mesh hop.

---

## Quick start

1. SSH to the gateway as `root`.
2. Run the read-only audit:

   ```sh
   sh scripts/00-audit.sh
   ```

3. Back up the configs:

   ```sh
   sh scripts/01-backup.sh
   ```

4. Apply changes **one at a time** and verify after each step.
5. If anything breaks, run `scripts/99-rollback.sh` or restore the backup tar.

> `ath0`, `ath1`, `ath03`, `ath01`, `wifi0`, `wifi1` and `phy3` are examples from the test device. Verify your names with `iw dev` and `uci show wireless`.

---

## Step 0 - Read-only audit

Run these before changing anything. Save the output locally; do **not** paste raw output into a public issue without redacting SSIDs, MACs and passwords.

```sh
# System
uname -a
cat /etc/openwrt_release
free
uptime

# Radios and interfaces
iw dev
iwinfo
ip -br addr
ip route show default

# Wireless config (passwords masked)
uci show wireless | sed -E "s/(key|password|passphrase|psk|sae_password)='[^']*'/\1='***'/g"

# Live hostapd configs (passwords masked)
for f in /var/run/hostapd-*.conf; do
  echo "===== $f ====="
  grep -vE "^(wpa_passphrase|sae_password|wpa_psk|wpa_psk_file)=" "$f"
done

# 5 GHz HE capabilities
iw phy phy3 info | sed -n '/HE PHY Capabilities/,/HE RX MCS/p'
iw phy phy3 info | grep -iE "beamform|MU-MIMO|OFDMA|TWT|BSS color|HE160"

# Regulatory
iw reg get

# Backhaul and clients (Qualcomm tool)
wlanconfig ath15 list
wlanconfig ath1 list
wlanconfig ath0 list

# Bridge / backhaul VLAN
bridge fdb show | grep ath15.10
brctl showmacs br-lan

# WAN / offload / QoS
ip link show eth0
tc qdisc show
tc class show dev eth0
lsmod | grep -Ei "nss|ecm|nf_flow"
opkg list-installed | grep -Ei "sqm|iperf|cake"
sysctl net.ipv4.tcp_congestion_control net.core.default_qdisc

# DNS
cat /tmp/resolv.conf.d/resolv.conf.auto

# Idle latency
ping -c 10 1.1.1.1
```

Full audit notes: [`docs/AUDIT.md`](docs/AUDIT.md).

---

## Step 1 - Back up

```sh
sh scripts/01-backup.sh
```

This creates a tar in `/tmp`. Copy it off the device before making changes.

Recommended files:

```text
/etc/config/wireless
/etc/config/network
/etc/config/firewall
/etc/config/dhcp
/etc/config/ssid-steering
/etc/config/system
/etc/config/mcsd
```

---

## Step 2 - Band steering

The gateway had Nokia `ssid-steering` installed but disabled.

```sh
uci set ssid-steering.global.enable='1'
uci set ssid-steering.global.private_vaps='ath0'
uci set ssid-steering.global.public_vaps='ath1'
uci commit ssid-steering
/etc/init.d/ssid_steering restart
```

Verify:

```sh
ps w | grep -i ssidsteer | grep -v grep
cat /etc/config/ssid-steering
```

Expected:

```text
private=ath0
public=ath1
```

`private_vaps` is usually the 2.4 GHz VAP and `public_vaps` the 5 GHz VAP. Verify with `uci show wireless` on your device.

Full details: [`docs/CHANGES.md`](docs/CHANGES.md).

---

## Step 3 - 2.4 GHz channel planning

The gateway was configured for channel 6 but was actually running on channel 1, with the mesh nodes also on channel 1.

```sh
uci set wireless.wifi0.channel='11'
uci set wireless.wifi0.default_channel='11/20'
uci set wireless.wifi0.previous_channel='11/20'
uci commit wireless
wifi reload
```

Wait 60-120 seconds. `wifi reload` reloads **all** radios, so the 5 GHz backhaul will drop briefly.

Verify:

```sh
iw dev ath0 info
```

The mesh nodes may follow the gateway's 2.4 GHz channel automatically. Check them too:

```sh
# on each node
iw dev ath0 info
```

> If you want to stagger channels (gateway 11, nodes 1/6), the mesh controller may override it. Verify before relying on it.

---

## Step 4 - Disable an unused/test SSID

A test SSID with a weak password was broadcasting on the gateway and the nodes.

On the gateway (VAP name is an example):

```sh
uci set wireless.ath03.disabled='1'
uci commit wireless
wifi reload
```

On a node, avoid a full radio reload by disabling the BSS through hostapd:

```sh
uci set wireless.ath01.disabled='1'
uci commit wireless
hostapd_cli -p /var/run/hostapd-wifi0 -i ath01 disable
hostapd_cli -p /var/run/hostapd-wifi0 -i ath01 status
```

Expected:

```text
state=DISABLED
```

If the VAP is on a different radio or the socket path differs:

```sh
find /var/run -maxdepth 2 -name "ath01"
```

> Nodes without SSH access cannot be changed remotely. Disable the test SSID there via the vendor app or after gaining access.

---

## Step 5 - 5 GHz: 160 MHz DFS vs 80 MHz non-DFS

The test setup used **channel 52 (DFS), 160 MHz, 24 dBm**. This gave the best peak throughput; the wireless backhaul negotiated 2x2 HE160 at 864/864 Mbps or better.

Keep it if:

- DFS radar events are rare in your area
- you want maximum LAN/backhaul throughput
- the mesh nodes follow the channel correctly

Consider **channel 149, 80 MHz, 30 dBm** if:

- you see DFS radar disconnects
- you need more range/stability than peak speed
- your clients do not benefit from 160 MHz

Optional 80 MHz / ch149 change:

```sh
uci set wireless.wifi1.channel='149'
uci set wireless.wifi1.htmode='HT80'
uci set wireless.wifi1.default_channel='149/80'
uci set wireless.wifi1.previous_channel='149/80'
uci commit wireless
wifi reload
```

> **Warning:** changing the 5 GHz channel on the gateway can break the wireless backhaul if the nodes do not follow. Have physical access or a rollback path ready.

---

## Step 6 - OFDMA, MU-MIMO, BSS color, TWT

Do not enable features blindly. Audit first.

### OFDMA

OFDMA is part of 802.11ax and is normally enabled at the radio level by `wifihostd`/`qcawifi`. Check the driver strings/logs:

```sh
strings /usr/bin/wifihostd | grep -i ofdma
logread | grep -i ofdma
```

If OFDMA is already enabled, no per-VAP change is needed.

### MU-MIMO

Check the PHY capabilities:

```sh
iw phy phy3 info | grep -iE "beamform|MU-MIMO"
```

If you only see `SU Beamformer` / `SU Beamformee` and `Full Bandwidth UL MU-MIMO` (no `MU Beamformer`), the radio does not support **DL MU-MIMO**. Also check the peer:

```sh
wlanconfig ath15 list
```

If it reports `MU capable: No`, do **not** enable `he_mubfer` / `vhtmubfer`. It will not help and may add sounding overhead.

If your hardware and clients do support it, the Nokia UCI options are typically:

```sh
uci set wireless.ath1.he_mubfer='1'
uci set wireless.ath1.vhtmubfer='1'
uci set wireless.ath1.he_ulmumimo='1'
uci set wireless.ath1.he_ul_mimo='1'
uci commit wireless
wifi reload
```

Verify the generated hostapd config after reload:

```sh
grep -iE "mu|beamform" /var/run/hostapd-ath1.conf
```

### BSS color

Check:

```sh
uci show wireless.qcawifi | grep -i bss_color
```

If `ap_bss_color_collision_detection='1'`, collision detection is already on. Leave it to the driver unless you have a specific multi-BSS deployment.

### TWT

TWT is a power-saving feature, not a speed feature. It can add latency for always-on clients. The hardware in this test reported `TWT Responder`, but TWT was left off.

If you want to experiment (2.4 GHz IoT devices are the usual target):

```sh
uci set wireless.ath0.he_twt_responder='1'
uci commit wireless
wifi reload
```

Test battery life and latency before keeping it.

---

## Step 7 - Roaming

What was already enabled:

```sh
uci get wireless.ath0.rrm
uci get wireless.ath1.rrm
```

Expected: `1` (802.11k radio resource measurement).

Nokia's `ssid-steering` service uses the local RRM information to steer dual-band clients. That is the intended mechanism on this firmware.

About 802.11r/11v:

- The hostapd binary supports `ieee80211r`, `ft_over_ds`, `ft_psk_generate_local`, `bss_transition` and `mobility_domain`.
- The Nokia UCI layer does **not** expose all of them in a documented way.
- Forcing them by editing `/var/run/hostapd-*.conf` is not persistent and can break clients.
- Leave `rrm='1'` + `ssid-steering` unless you can test 802.11r with your exact clients.

If you manage a controlled network and want to test 11r, do it on a non-critical VAP first and verify with a client that supports FT-PSK.

---

## Step 8 - SQM/QoS and bufferbloat

Test bufferbloat before installing anything:

```sh
# Idle
ping -c 10 1.1.1.1

# While a large download is running
ping -c 20 1.1.1.1
```

In the test environment:

- Idle: 42 ms average
- Loaded: 41 ms average, 51 ms max

That is an **A+** result. SQM was not needed and was left off.

If your loaded latency rises significantly:

1. Check whether the gateway already has a shaper:

   ```sh
   tc qdisc show
   tc class show dev eth0
   ```

2. Check for NSS/ECM offload before adding `flow_offloading`:

   ```sh
   lsmod | grep -Ei "nss|ecm|nf_flow"
   ```

3. Only then consider `sqm-scripts` or a `tc`/CAKE shaper. Do not stack SQM on top of an existing NSS shaper without measuring.

---

## Step 9 - WAN side

### Double NAT

Check the default route and WAN address:

```sh
ip route show default
ip -br addr show eth0
```

In the test environment the gateway was `192.0.0.2/27` behind `192.0.0.1` (the upstream router/ODU). This is **double NAT**. It does not reduce throughput, but it can affect port forwarding, UPnP and some games.

You can only remove it if the upstream device supports bridge mode or you can put the gateway in the upstream DMZ. That is usually an ISP/ODU limitation, not an OpenWrt setting.

### MTU

```sh
ip link show eth0
```

The test device used MTU `1440`. Leave it unless you can prove a larger path MTU works. Many upstream FWA/ODU links use a reduced MTU.

Optional path-MTU probe (only if the upstream allows DF/ICMP):

```sh
ping -c 1 -M do -s 1412 1.1.1.1   # 1412 + 28 = 1440
```

### DNS

```sh
cat /tmp/resolv.conf.d/resolv.conf.auto
nslookup example.com
```

The test environment used AdGuard DNS. It was fast and already provides filtering. No change was needed.

### Offload

```sh
tc qdisc show dev eth0
lsmod | grep -Ei "nss|ecm|nf_flow"
```

If `nsshtb`, `ecm` and `nf_flow_table_hw` are present, NSS/ECM offload is already active. Do **not** enable generic `flow_offloading` blindly; it can conflict with the vendor offload path.

---

## Optional - Wi-Fi Calling (VoWiFi) over IPv6

If Wi-Fi Calling does not register and the carrier ePDG is only reachable over IPv6, use the IPv6 passthrough helper. It advertises the WAN `/64` on the LAN, answers proxy NDP upstream, keeps a `/128` return route per client, adds one scoped `ACCEPT` rule in Nokia's `FORWARD_IPV6_PREFIX` chain, and redirects client DNS to the router for DNS64/NAT64 AAAA answers.

The watchdog also handles three things that silently break VoWiFi later:

- **Prefix rotation:** it follows the new WAN `/64`, re-advertises old prefixes with preferred lifetime 0, and rebuilds proxy-NDP/`/128` entries.
- **Resolver drift:** Nokia rewrites the resolver files on WAN events, which removes DNS64. The watchdog re-asserts the upstream DNS64 resolver and backs up the vendor files.
- **Native-IPv6 ePDG that this ISP cannot route back:** IKE gets replies but ESP never returns. Pin the ePDG hostname to a working NAT64 address with `EPDG_OVERRIDES` in `/etc/vowifi-ipv6.conf` (see `docs/VOWIFI-IPV6.md` 6.8). The key format is `mnc=addr` or `mcc:mnc=addr`, so Jio (`mcc405`) and Vi (`mcc404`) can be pinned together. Use each carrier's own IPv4 through NAT64, never another carrier's ePDG.

Phones behind a mesh node often never appear in the gateway's neighbour table, so the watchdog also discovers client addresses from `conntrack`.

```sh
sh scripts/07-vowifi-ipv6-setup.sh
sh scripts/09-vowifi-persist.sh     # make it survive a gateway reboot
```

`09` is required: `/etc` is a tmpfs on this device, so `07` alone is lost on
reboot. `09` puts the ePDG override in persistent UCI (`dhcp.ndk.address`, read
by `dnsmasq` at S19) and stores the scripts in `/configs/vowifi`, restored at
S99 by the vendor hook `/configs/pre_app_boot.sh`.

Verify:

```sh
uci show dhcp.ndk | grep address
grep address= /var/etc/dnsmasq.conf.ndk
cat /tmp/vowifi-persist.log
ip6tables -S FORWARD_IPV6_PREFIX | head
ip -6 neigh show proxy
nslookup -type=AAAA ipv4only.arpa 127.0.0.1
nslookup -type=AAAA <EPDG_FQDN> 127.0.0.1
conntrack -L -f ipv6 | grep -E 'dport=4500|proto=50'
```

Expected: the ePDG resolves to a `64:ff9b::` address, the IPsec flow shows `[ASSURED]`, and the phone displays Wi-Fi Calling. If the tunnel is `[ASSURED]` but the icon is still missing, the IPsec path is fine and the carrier's IMS registration is being rejected.

After an ODU reboot (WAN prefix rotation) the router self-heals; the phone's
cached NAT64 answer stays valid because `64:ff9b::/96` never changes. After a
gateway reboot the UCI override is live before `dnsmasq` finishes starting, the
S99 hook restores the scripts, and the phone re-registers on its own.

### Android / Samsung: stale ePDG cache

The router can be perfect and a Samsung device can still fail, because it
caches the ePDG server pool inside `com.sec.epdg` and keeps using an old
address after the carrier rotates it. The phone then retransmits IKE to a dead
IP and ends with `ERIS_NO_IKE_SA_INIT_RESPONSE`. A phone reboot does not clear
it. Fix it once with the helper (run on the PC with `adb`, not on the router):

```sh
ADB="/c/platform-tools/platform-tools/adb.exe" sh scripts/10-fix-samsung-epdg-cache.sh
```

It runs `pm clear com.sec.epdg`, opens Wi-Fi Calling settings, and verifies the
next IKE goes to the router's NAT64 answer. `pm clear` turns the Wi-Fi Calling
toggle off, so re-enable it. After this the cache holds the correct address and
survives reboots; the router's DNS override is already persistent.

This is a device-side one-time fix. Do not try to redirect the IPv6 NAT64 path
on the gateway: this firmware has no `ip6tables` nat table (NAT64 is offloaded
through NSS/`nat46`), so the address must be corrected on the phone.

Rollback:

```sh
sh scripts/08-vowifi-ipv6-rollback.sh
```

Full root cause, exact commands, verification and troubleshooting: [`docs/VOWIFI-IPV6.md`](docs/VOWIFI-IPV6.md).

> This exposes global IPv6 to LAN clients. The vendor IPv6 firewall stays enabled; only one prefix-scoped `ACCEPT` rule is added. Do not run it on an IPv4-only ISP. While DNS64 is active the router resolver points at the upstream ISP resolver, so DNS-based ad filtering is off.

---

## Step 10 - Verification

```sh
sh scripts/05-verify.sh
sh scripts/06-check-drift.sh   # read-only: UCI vs live, exits 1 on drift
```

Or manually:

```sh
iw dev ath0 info
iw dev ath1 info
ps w | grep -i ssidsteer | grep -v grep
wlanconfig ath15 list
wlanconfig ath1 list
wlanconfig ath0 list
hostapd_cli -p /var/run/hostapd-wifi0 -i ath01 status
logread | grep -iE "hostapd|wifi.*(fail|error)" | tail -20
```

Client-side checks:

```sh
# Windows
netsh wlan show interfaces

# Linux
iw dev wlan0 link
```

Look for:

- 5 GHz band, channel 52 (or your chosen channel)
- 2x2 / HE or VHT rates
- strong RSSI
- no 2.4 GHz clients when dual-band clients are present
- backhaul peers with `IEEE80211_MODE_11AXA_HE160`

---

## Step 11 - Rollback

```sh
sh scripts/99-rollback.sh
```

Or restore the backup:

```sh
tar xzf /tmp/gw-backup-YYYYMMDD-HHMMSS.tar.gz -C /
wifi reload
```

If the mesh does not recover, reboot the gateway and nodes.

---

## Troubleshooting

See [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md).

Common issues:

- `wifi reload` takes 60-120 seconds; SSH may drop. Wait and reconnect.
- A mesh node may not follow a channel change; revert if the backhaul does not recover.
- If hostapd fails to start, check `/tmp/hostapd.txt` and restore the backup.
- If the test SSID is still visible, that node was not changed (no SSH access).
- If Ethernet is slow but Wi-Fi is fast, test the client's Ethernet adapter first.
- If DFS radar causes drops, switch to 80 MHz / channel 149.
- If Wi-Fi Calling does not register, check the IPv6 ePDG path in [`docs/VOWIFI-IPV6.md`](docs/VOWIFI-IPV6.md).

---

## Sanitization

This repo contains **no real credentials**. See [`docs/SANITIZATION.md`](docs/SANITIZATION.md).

- MAC addresses are shown as `AA:BB:CC:DD:EE:FF`
- Serials are shown as `<SERIAL>`
- SSIDs are shown as `<MAIN_SSID>`, `<TEST_SSID>`, `<DEFAULT_NOKIA_SSID>`, `<BACKHAUL_SSID>`
- Passwords are shown as `<WIFI_PASSWORD>`
- Public IPs are shown as `<PUBLIC_IP>`
- Private LAN IPs are examples only; replace them with yours

The audit script prints live values on your device. Do not paste raw output into a public issue.

---

## Related repositories

- **[nokia-wifi6-guide](https://github.com/ifykyk0/nokia-wifi6-guide)** -
  enable 802.11ax (Wi-Fi 6) on a Nokia AAP321NK node stuck in 802.11ac using
  the TR-069 CFG path, with screenshots and verification.
- **[nokia-wifi6-oneclick](https://github.com/ifykyk0/nokia-wifi6-oneclick)** -
  one-command flow for the same TR-069 CFG method.

---

## License

MIT. See [`LICENSE`](LICENSE).
