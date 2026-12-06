# Troubleshooting

## SSH drops during `wifi reload`

**Symptom:** the SSH session freezes or disconnects right after `wifi reload`.

**Cause:** `wifi reload` tears down and rebuilds every radio, including the 5 GHz backhaul. On this device it takes 60-120 seconds.

**Fix:** wait, then reconnect. Do not power-cycle during the reload. If you are connected over Wi-Fi, connect over Ethernet or the gateway's LAN port first.

---

## Backhaul does not come back after a channel change

**Symptom:** nodes show as offline, clients lose connectivity, `wlanconfig ath15 list` is empty.

**Cause:** the gateway's 5 GHz channel changed and the nodes did not follow, or DFS moved the channel.

**Fix:**

1. Wait 2 minutes. The mesh controller may re-form the backhaul.
2. If not, revert the 5 GHz change:

   ```sh
   uci set wireless.wifi1.channel='52'
   uci set wireless.wifi1.htmode='HT160'
   uci set wireless.wifi1.default_channel='52/160'
   uci set wireless.wifi1.previous_channel='52/160'
   uci commit wireless
   wifi reload
   ```

3. If still down, reboot the gateway, then the nodes.
4. Worst case, restore the config backup:

   ```sh
   tar xzf /tmp/gw-backup-YYYYMMDD-HHMMSS.tar.gz -C /
   reboot
   ```

---

## Test SSID is still visible

**Cause:** it is enabled on a node you did not change. In the test device the third node had SSH intentionally disabled.

**Fix:** disable it from the vendor app, or after gaining SSH access:

```sh
uci set wireless.<vap>.disabled='1'
uci commit wireless
hostapd_cli -p /var/run/hostapd-wifi0 -i <vap> disable
```

Find the VAP name with:

```sh
uci show wireless | grep -B2 -A6 "ssid="
```

---

## hostapd fails to start

**Symptom:** `hostapd_cli` says `Could not connect to hostapd`, or a radio is missing from `iw dev`.

**Fix:**

```sh
logread | tail -100
cat /tmp/hostapd.txt 2>/dev/null
```

Common causes:

- Invalid channel/width for the regulatory domain
- A VAP referencing a missing radio
- A malformed UCI value

Restore the backup and reboot:

```sh
tar xzf /tmp/gw-backup-YYYYMMDD-HHMMSS.tar.gz -C /
reboot
```

---

## Weak 2.4 GHz after moving to channel 11

**Cause:** channel 11 may be more congested than 1 or 6 in your area.

**Fix:** run a scan and pick the cleanest of 1, 6, 11:

```sh
iw dev ath0 scan | grep -E "DS Parameter set|signal:" | head -60
```

Then set the cleanest channel. Remember to update `default_channel` and `previous_channel` too.

---

## Clients stay on 2.4 GHz despite band steering

**Cause:** band steering is a hint, not a mandate. Some clients ignore it, and some IoT devices only support 2.4 GHz.

**Fix:**

- Check the client actually supports 5 GHz.
- Check RSSI on both bands:

  ```sh
  wlanconfig ath0 list
  wlanconfig ath1 list
  ```

- Move closer to the node for the initial association, then walk away.
- Do not force 5 GHz-only for IoT VAPs.

---

## 5 GHz keeps dropping (DFS radar)

**Symptom:** channel changes by itself, brief disconnects, `logread` shows `DFS` / `radar`.

**Cause:** ch52 is a DFS channel. Radar detection forces a channel move.

**Fix:** switch to a non-DFS 80 MHz channel:

```sh
uci set wireless.wifi1.channel='149'
uci set wireless.wifi1.htmode='HT80'
uci set wireless.wifi1.default_channel='149/80'
uci set wireless.wifi1.previous_channel='149/80'
uci commit wireless
wifi reload
```

You lose peak 160 MHz throughput but gain stability.

---

## Wi-Fi Calling does not register

**Symptom:** the phone connects to Wi-Fi, but Wi-Fi Calling is missing or fails to register. Other clients may also lack a global IPv6 address.

**Cause:** several independent problems can each break it:

1. the carrier ePDG is not reachable over IPv4;
2. the LAN has no global IPv6 prefix, or the ISP rotated the prefix and clients kept old addresses;
3. Nokia's `FORWARD_IPV6_PREFIX` chain rejects LAN-to-WAN IPv6 with `icmp6-policy-fail`;
4. the resolver does not return DNS64/NAT64 AAAA records for the ePDG — Nokia rewrites the resolver files on every WAN event, which silently removes DNS64;
5. a phone behind a mesh node has no proxy-NDP entry or `/128` return route, so the ePDG's replies are dropped upstream;
6. the phone picks a **native-IPv6** ePDG that this ISP cannot route back — IKE gets replies but ESP never returns, so IMS registration cannot complete.

**Quick check:**

```sh
ip -6 addr show dev eth0 scope global
grep -E 'prefix|AdvPreferredLifetime' /etc/radvd.conf
ip6tables -S FORWARD_IPV6_PREFIX | head
ip -6 neigh show proxy
ip -6 route show dev br-lan | grep '/128'
nslookup -type=AAAA ipv4only.arpa 127.0.0.1
nslookup -type=AAAA <EPDG_FQDN> 127.0.0.1
nslookup -type=A    <EPDG_FQDN> 127.0.0.1
conntrack -L -f ipv6 | grep -E 'dport=4500|proto=50'
sed -n '/^# BEGIN vowifi-epdg$/,/^# END vowifi-epdg$/p' /etc/dnsmasq.ndk.conf
uci show dhcp.ndk | grep address
grep address= /var/etc/dnsmasq.conf.ndk
cat /tmp/vowifi-persist.log
tail -20 /tmp/vowifi-ipv6.log
```

A working setup shows: the current `/64` in `radvd.conf`, the phone's address
in the proxy table, a `/128` route to `br-lan`, a `64:ff9b::...` AAAA for the
ePDG, and a UDP 4500 flow without `[UNREPLIED]`.

**If it worked and then stopped:** check whether the WAN prefix rotated
(`ip -6 addr show dev eth0 scope global`) and whether the resolver files went
back to a non-DNS64 server (`cat /etc/dns_resolv_ipv4.conf`). The watchdog log
should show `radvd updated prefix=...` and `resolver -> ... (DNS64)`. Re-run
the installer if the watchdog is not enabled.

**If `conntrack -L -f ipv6 | grep 'proto=50'` shows outbound ESP with 0 reply
packets:** the phone is using a native-IPv6 ePDG that this ISP cannot route
back. Pin the hostname to a working NAT64 address in
`/etc/vowifi-ipv6.conf` (see `VOWIFI-IPV6.md` 6.8) and re-run the installer:

```sh
EPDG_OVERRIDES='070=64:ff9b::312c:befd;840=64:ff9b::312c:befd;855=64:ff9b::312c:befd;856=64:ff9b::312c:befd;861=64:ff9b::312c:befd;870=64:ff9b::312c:befd'
```

**After an ODU or gateway reboot the icon dies again:** the WAN prefix rotated
and the phone cached the old ePDG answer. After an **ODU** reboot the router
self-heals and the phone may need one airplane-mode toggle. After a **gateway**
reboot it should come back on its own; if it does not, check:

```sh
uci show dhcp.ndk | grep address     # persistent override present?
grep address= /var/etc/dnsmasq.conf.ndk
cat /tmp/vowifi-persist.log          # S99 hook ran?
ps w | grep '[v]owifi-ipv6.sh'       # exactly one watchdog?
```

If the UCI list is empty, re-run `sh scripts/09-vowifi-persist.sh`.

**If the tunnel is `[ASSURED]` but the icon is still missing:** the IPsec path
is fine; the carrier's IMS core is rejecting the registration. Check the
phone's Wi-Fi Calling setting, carrier provisioning and the ePDG hostname the
phone resolves. A weak 5 GHz link or a two-hop mesh backhaul can also make the
tunnel flap, so the icon never stays.

**Fix:** follow [`VOWIFI-IPV6.md`](VOWIFI-IPV6.md), or run the installers:

```sh
sh scripts/07-vowifi-ipv6-setup.sh
sh scripts/09-vowifi-persist.sh
```

**Rollback:**

```sh
sh scripts/08-vowifi-ipv6-rollback.sh
```

> Do not disable the IPv6 firewall or add broad `ACCEPT` rules. The fix adds one prefix-scoped rule and keeps the vendor `REJECT` in place.

**Phone never even tries (Android, a second SIM, or a tablet):** if the router
is healthy and Jio works on one phone, but another phone/SIM never registers,
check whether it sends an ePDG query at all:

```sh
tcpdump -i br-lan -n 'udp port 53 or udp port 500 or udp port 4500'
```

Toggle Wi-Fi Calling off/on during the capture. You should see a DNS query for
`epdg.epc.mnc<mnc>.mcc<mcc>.pub.3gppnetwork.org`, then UDP 500 IKE. **No DNS
query means the phone's IMS is not starting discovery** — that is not a router
problem. Check the per-SIM Wi-Fi Calling toggle (dual-SIM phones have one per
SIM), reboot the phone, install any carrier-settings update, and confirm the
carrier has provisioned VoWiFi for that number. A Wi-Fi-only tablet cannot do
VoWiFi.

If the query happens but the answer is a native `2402:...` address, the ePDG
pin for that carrier is missing (see `VOWIFI-IPV6.md` 6.8; Vi uses `mcc404`).
If the query happens and the answer is `64:ff9b::...` but there is no IKE, the
phone is not starting the IPsec tunnel; if IKE goes out with no reply, the
NAT64 target for that carrier is wrong.

**IKE goes out but the phone keeps retransmitting and never gets a reply
(Samsung / One UI):** the phone is using a **stale ePDG address cached inside
`com.sec.epdg`**. The router answer is correct, but Samsung's IMS stack ignores
the fresh DNS answer and reuses an old server pool. This was seen on a Galaxy
Tab S9 FE (SM-X516B, CSC INS): the cache held `49.44.190.242` while DNS and the
live ePDG were `49.44.190.253`, so every `IKE_SA_INIT` timed out with
`ERIS_NO_IKE_SA_INIT_RESPONSE`, and the service then throttled itself
(`ThrottleManager: TIMEOUT_ERROR`).

Confirm from the device over ADB:

```sh
adb shell logcat -d -v time | grep -E 'initiating IKE_SA|ERIS_NO_IKE_SA_INIT_RESPONSE|resetEpdgServerIpAddressAndPool'
adb shell dumpsys carrier_config | grep -E 'epdg_static_address|epdg_address'
```

If the log shows `initiating IKE_SA ... to <wrong IP>` while
`nslookup -type=AAAA <EPDG_FQDN> 127.0.0.1` on the router returns the correct
`64:ff9b::...`, clear the cached pool and force a fresh lookup:

```sh
adb shell pm clear com.sec.epdg          # clears the stale ePDG server pool
adb shell am force-stop com.sec.epdg
```

Then on the tablet: **Settings -> Connections -> Wi-Fi Calling -> toggle OFF,
then ON**. `pm clear` also resets the Wi-Fi Calling toggle to **off**, so you
must turn it back on.

On the next attempt the log should show
`resetEpdgServerIpAddressAndPool, reason=RESET_ALL`,
`Setting epdg server ip address from FQDN`, then
`initiating IKE_SA ... to 64:ff9b::312c:befd`. A full `IKE_AUTH` + ESP exchange
plus `EpdgEvent onEpdgConnected ... EpdgConnected=true` and
`onRegistered[0]: VoWifi is connected` means the tunnel is up.

A tablet reboot alone does **not** clear this cache (it lives in
`/data/data/com.sec.epdg`), which is why it looks like a carrier or router
problem. The cache is a one-time device issue, not a router setting: the
persistent DNS override already returns the correct address, so once the cache
holds the right IP it survives later reboots.

**Airplane-mode test (forces a fresh Wi-Fi-only registration):** to tell a
handover failure apart from a discovery failure, put the phone in **airplane
mode with Wi-Fi on**, then capture on the router:

```sh
tcpdump -i br-lan -n 'ether host AA:BB:CC:DD:EE:FF and (udp port 53 or udp port 500 or udp port 4500 or proto 50)'
```

A fresh WLAN registration sends `IKE_SA_INIT` directly, without the
LTE-to-Wi-Fi handover logic (`getHandoverThresholdMet: false`,
`HandoverConnectingState ... IPSEC_CONN_FAIL`). If IKE appears here but not
during normal use, the problem is handover policy on the phone, not the
network.

---

## Internet feels laggy after the VoWiFi work (slow page load, buffering, high ping)

**Symptom:** after applying and then rolling back the VoWiFi IPv6 setup, every
client feels slow: pages take long to start, video buffers, ping looks high.
A speed test still shows a healthy WAN.

**What to check (read-only):**

```sh
# 1. Is the WAN actually healthy?
ping -c 20 8.8.8.8
ping -c 10 1.1.1.1

# 2. Is DNS slow or uncached?
grep -E 'cache-size' /var/etc/dnsmasq.conf.ndk
grep -E 'cachesize' /etc/config/dhcp
time nslookup example.com 127.0.0.1
time nslookup example.com 127.0.0.1   # second run should be ~0.00s

# 3. Did the Wi-Fi tuning survive a reboot?
uci show wireless.wifi0 | grep -E 'channel|htmode'
uci show wireless.wifi1 | grep -E 'channel|htmode'
uci show wireless.ath03 | grep -E 'ssid|disabled'
iw dev ath0 info | grep -E 'channel|width'
iw dev ath1 info | grep -E 'channel|width'
```

**Root causes seen in this environment:**

1. **DNS cache disabled.** Nokia ships `option cachesize '0'`, so every lookup
   goes to the upstream resolver. With Secure DNS (AdGuard, `94.140.14.14`)
   at ~105 ms RTT, a page with 20 new domains spends ~2 s in DNS alone.
2. **Wi-Fi tuning drifted after a reboot.** `/etc/config/wireless` was
   regenerated at boot and came back with 2.4 GHz on ch6 (instead of ch11),
   `SYNCTEST` enabled, and 5 GHz saved as `HT80` (live was still 160 MHz).
   A reboot would have dropped 5 GHz to 80 MHz.
3. **Idle-phone ping is not the problem.** Pinging an idle phone from the
   router shows 60-120 ms because of Wi-Fi power save (`dtim_period=1`,
   `bintval=100`). It is not packet loss. Check `tx_xretry` instead: if it is
   not growing, the radio is clean.

**Fix 1 - enable the DNS cache (persistent):**

```sh
uci set dhcp.ndk.cachesize='1000'
uci commit dhcp
/etc/init.d/dnsmasq restart
grep cache-size /var/etc/dnsmasq.conf.ndk    # cache-size=1000
time nslookup example.com 127.0.0.1          # first ~0.1 s
time nslookup example.com 127.0.0.1          # second ~0.01 s
```

Rollback:

```sh
uci set dhcp.ndk.cachesize='0'
uci commit dhcp
/etc/init.d/dnsmasq restart
```

**Fix 2 - re-apply the saved Wi-Fi config (no radio reload):**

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
hostapd_cli -p /var/run/hostapd-wifi0 -i ath03 status   # state=DISABLED
```

The saved 2.4 GHz channel only takes effect on the next `wifi reload` or
reboot. Do **not** run `wifi reload` over the wireless backhaul unless you
have a second path to the gateway.

**If it is still slow:**

- Check the client RSSI. `-74 dBm` on 160 MHz is usable but weak; move the
  client or node closer, or fall back to 80 MHz.
- Check the backhaul: `wlanconfig ath15 list` and `iw dev ath16 link` on the
  node. A two-hop chain halves the airtime. Ethernet backhaul is the real fix.
- Check `conntrack -L | grep -E 'dport=(500|4500)'`. An `UNREPLIED` IKE flow
  means a phone is retrying a dead IPv4 ePDG. Toggle Wi-Fi Calling or reboot
  the phone to clear it.

---

## Wi-Fi is fast, Ethernet is slow

**Symptom:** ~80-100 Mbps over Wi-Fi, ~20-24 Mbps over Ethernet.

**Cause:** the client's Ethernet adapter. In the test device a USB Ethernet adapter negotiated 100 Mbps but delivered only ~24 Mbps.

**Fix:**

1. Test the adapter on another machine.
2. Try a different USB port (USB 2 vs USB 3).
3. Replace the adapter or use the built-in Ethernet port.
4. Confirm the link speed:

   ```powershell
   Get-NetAdapter | Select-Object Name, LinkSpeed, Status
   ```

Do not blame the mesh until the adapter is ruled out.

---

## Low throughput but strong signal

Check in this order:

1. **Band and width** on the client:

   ```sh
   iw dev wlan0 link
   ```

   Look for 5 GHz, 80/160 MHz, 2x2, HE/VHT.

2. **Backhaul rate**:

   ```sh
   wlanconfig ath15 list
   ```

   If the peer is at a low PHY rate or high retries, the mesh hop is the bottleneck.

3. **Airtime** — are legacy 2.4 GHz clients busy? `wlanconfig ath0 list`.

4. **CPU** — `top`, `uptime`. NSS offload should keep CPU low for forwarding.

5. **WAN** — test with a LAN `iperf3` server to separate Wi-Fi from ISP.

---

## Bufferbloat got worse after enabling something

SQM was intentionally not enabled because bufferbloat was already A+. If you added SQM or a shaper, remove it:

```sh
opkg remove sqm-scripts luci-app-sqm
/etc/init.d/sqm stop
/etc/init.d/sqm disable
```

Then re-test idle and loaded latency.

---

## Nothing works / need a full reset

1. Restore the config backup.
2. Reboot.
3. If the web UI is unreachable, use failsafe mode and `firstboot`, then restore the backup.

Never publish a backup tar: it contains SSIDs, PSKs and MAC addresses.

---

## Diagnostic commands worth saving

```sh
# One-shot snapshot
{
  date
  uname -a
  iw dev
  iwinfo
  ip -br addr
  ip route
  uci show wireless | sed -E "s/(key|password|passphrase|psk|sae_password)='[^']*'/\1='***'/g"
  wlanconfig ath15 list
  wlanconfig ath1 list
  wlanconfig ath0 list
  logread | tail -50
} > /tmp/snapshot.txt
```

Redact `/tmp/snapshot.txt` before sharing it.
