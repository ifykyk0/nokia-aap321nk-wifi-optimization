# Mesh Node Access (SSH + Web UI)

This note documents a practical way to access Nokia `AAP321NK` mesh nodes on a
local LAN: SSH access pattern, how to reach the gateway through a node, and how
to enable the node's LuCI web UI when it is installed but not running.

It is written for a lab/LAN setup. Do not expose the node web UI or SSH to the
internet.

## Topology (example)

| Role | Example LAN IP | Notes |
|---|---|---|
| Gateway | `<ROUTER_LAN_IP>` (example `192.168.18.1`) | Main router |
| Node A | `<NODE_A_LAN_IP>` (example `192.168.18.4`) | Mesh extender with SSH reachable |
| Node B | `<NODE_B_LAN_IP>` (example `192.168.18.3`) | Mesh extender; SSH/web UI may be disabled |

Replace placeholders with your own LAN addresses. Do not publish real public
IPs, MAC addresses, serial numbers, or credentials.

## 1. Find the nodes

From the gateway:

```sh
ip neigh show dev br-lan
brctl showmacs br-lan
```

From Windows (same LAN):

```powershell
ping 192.168.18.1
ping 192.168.18.3
ping 192.168.18.4
```

## 2. SSH access patterns

### Direct SSH to a reachable node

```powershell
ssh root@<NODE_A_LAN_IP>
```

### Reach the gateway through a reachable node (ProxyJump)

If direct SSH to the gateway is blocked from your PC, but the node is reachable:

```powershell
ssh -J root@<NODE_A_LAN_IP> root@<ROUTER_LAN_IP>
```

Example:

```powershell
ssh -J root@192.168.18.4 root@192.168.18.1
```

### Notes

- `scp` may need legacy SCP mode on these devices:

  ```powershell
  scp -O -J root@<NODE_A_LAN_IP> .\localfile root@<ROUTER_LAN_IP>:/tmp/localfile
  ```

- Avoid long inline remote shell commands with nested quotes from PowerShell.
  Prefer a small script uploaded with `scp -O`, then run `sh /tmp/script.sh`.
- Do not guess passwords or attempt credentials on a node you do not own/manage.

## 3. Check whether web UI is running on a node

On the node (SSH session):

```sh
netstat -lntp | grep -E ':80|:443|:8080'
uci show uhttpd
ls /etc/init.d/ | grep uhttpd
ps w | grep [u]httpd
```

If `uhttpd` is installed/configured but not listening, the web UI package is
present but the service is not running.

## 4. Enable LuCI/uhttpd web UI on the node

This was tested on an AAP321NK node where `uhttpd` and `/www` were already
present.

### Backup config

```sh
cp /etc/config/uhttpd /etc/config/uhttpd.bak-webui 2>/dev/null
```

### Make it reachable from LAN

```sh
uci set uhttpd.main.rfc1918_filter='0'
uci set uhttpd.main.redirect_https='0'
uci commit uhttpd
```

Why:
- `rfc1918_filter='0'` allows access from RFC1918 LAN clients (for example
  `192.168.x.x`).
- `redirect_https='0'` avoids HTTPS redirect issues when no valid cert/key is
  present.

### Create/init service (if missing)

If `/etc/init.d/uhttpd` does not exist, create it:

```sh
cat > /etc/init.d/uhttpd <<'EOF'
#!/bin/sh /etc/rc.common
START=50
USE_PROCD=1

start_service() {
	procd_open_instance
	procd_set_param command /usr/sbin/uhttpd -f -h /www -p 0.0.0.0:80 -p '[::]:80' -x /cgi-bin -t 60 -T 30 -k 20 -A 1
	procd_set_param respawn
	procd_close_instance
}
EOF
chmod +x /etc/init.d/uhttpd
```

### Enable and start

```sh
/etc/init.d/uhttpd enable
/etc/init.d/uhttpd start
```

### Verify

```sh
netstat -lntp | grep ':80'
```

Expected:

```text
tcp ... 0.0.0.0:80 ... LISTEN ... /usr/sbin/uhttpd
```

From another LAN device/browser:

```text
http://<NODE_LAN_IP>/
```

## 5. Set/reset the web UI password

The LuCI web UI uses the device's local user password (commonly `root`). If the
password is unknown, set a new one over SSH:

```sh
passwd
```

Non-interactive (use with care):

```sh
printf 'root:%s\n' '<NEW_STRONG_PASSWORD>' | chpasswd
```

Do not store plaintext passwords in scripts committed to a public repo.

## 6. If node has no SSH access

If a node is reachable on LAN but SSH/web UI is not available:

- Do **not** guess credentials.
- Check whether the node is managed by the Nokia app/gateway mesh UI.
- If the node was previously configured via TR-069/ACS, the same mechanism may be
  needed to push config changes.
- As a last resort, use vendor recovery/reset procedures (this may erase node
  config).

## 7. Rollback (disable web UI)

```sh
/etc/init.d/uhttpd stop
/etc/init.d/uhttpd disable
rm -f /etc/rc.d/*uhttpd
mv /etc/config/uhttpd.bak-webui /etc/config/uhttpd 2>/dev/null
```

If you only want to keep it installed but LAN-restricted, restore the original
`uhttpd` config backup instead.

## Security notes

- Keep management access on LAN only.
- Use a strong unique password.
- Prefer HTTPS with a valid certificate if you expose management beyond a
  trusted LAN (not recommended).
- Re-check after firmware updates: custom init scripts/config may be overwritten.
