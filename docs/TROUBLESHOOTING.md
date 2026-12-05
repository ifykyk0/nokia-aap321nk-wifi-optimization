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

**Cause:** the carrier ePDG is not reachable over IPv4, the LAN has no global IPv6 prefix, and/or Nokia's `FORWARD_IPV6_PREFIX` chain rejects LAN-to-WAN IPv6 with `icmp6-policy-fail`. A resolver without DNS64 also hides the IPv6 ePDG address.

**Quick check:**

```sh
ip -6 addr show dev br-lan scope global
ip6tables -S FORWARD_IPV6_PREFIX | head
ip -6 neigh show proxy
conntrack -L | grep -E 'dport=4500|proto=50'
```

**Fix:** follow [`VOWIFI-IPV6.md`](VOWIFI-IPV6.md), or run the installer:

```sh
sh scripts/07-vowifi-ipv6-setup.sh
```

**Rollback:**

```sh
sh scripts/08-vowifi-ipv6-rollback.sh
```

> Do not disable the IPv6 firewall or add broad `ACCEPT` rules. The fix adds one prefix-scoped rule and keeps the vendor `REJECT` in place.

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
