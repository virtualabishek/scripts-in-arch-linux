# ProtonVPN on Arch Linux (Omarchy)

**WireGuard setup using `wg-quick`**  
No NetworkManager required • Works with `iwd + systemd-networkd` • Free plan compatible

---

## Quick Notes

A few important things to remember:

### Why `wg-quick` instead of the ProtonVPN CLI?

Your system uses:

- `iwd`
- `systemd-networkd`

The official ProtonVPN CLI expects **NetworkManager** and can get stuck at "Connecting" without showing a useful error.

`wg-quick` talks directly to the WireGuard kernel module, so it works perfectly with your setup.

```text
You
 ↓
wg-quick
 ↓
WireGuard Kernel Module
 ↓
ProtonVPN Server
 ↓
Internet
```

### DNS Fix

This is usually a **one-time setup**:

```bash
sudo ln -sf /run/resolvconf/resolv.conf /etc/resolv.conf
```

If you ever see DNS-related errors or a signature mismatch again:

```bash
sudo resolvconf -u
```

### Config Expiration

The most common reason ProtonVPN suddenly stops working months later is that the WireGuard configuration expired.

Simply generate a new configuration file from ProtonVPN and replace the old one.

---

# Installed Packages

## wireguard-tools

Keep this package installed.

Provides:

- `wg`
- `wg-quick`

Used to create and manage WireGuard tunnels.

---

## openresolv

Keep this package installed.

Provides:

- `resolvconf`

Used by `wg-quick` to configure DNS when the VPN connects.

---

## Optional Cleanup

You can safely remove these packages if you're only using WireGuard:

```bash
sudo pacman -Rns protonvpn protonvpn-cli
```

---

# Daily Commands

## Connect

```bash
sudo wg-quick up proton
```

## Disconnect

```bash
sudo wg-quick down proton
```

## Check VPN Status

```bash
sudo wg show
```

## Refresh DNS

```bash
sudo resolvconf -u
```

---

# Auto-Connect on Boot (Optional)

## Enable

```bash
sudo systemctl enable wg-quick@proton
```

## Disable

```bash
sudo systemctl disable wg-quick@proton
```

## Enable and Start Immediately

```bash
sudo systemctl enable --now wg-quick@proton
```

---

# Free Plan Limitations

## Included

- Unlimited data
- No logs
- 1 device
- Free servers in:
  - United States
  - Netherlands
  - Japan

## Not Included

- High-speed Plus servers
- Streaming support
- P2P/Torrent support
- Kill Switch
- NetShield

---

# When the Configuration Expires

If the VPN suddenly stops connecting after several months:

### 1. Generate a New WireGuard Config

Visit:

```text
https://account.proton.me/u/0/vpn/downloads
```

Navigate to:

```text
WireGuard
→ GNU/Linux
→ Free Servers
→ Create
```

### 2. Replace the Old Config

```bash
sudo mv ~/Downloads/new.conf /etc/wireguard/proton.conf
```

### 3. Reconnect

```bash
sudo wg-quick up proton
```

---

# Setting This Up on Another Arch System

### Install Required Packages

```bash
sudo pacman -S wireguard-tools openresolv
```

### Fix resolv.conf

```bash
sudo ln -sf /run/resolvconf/resolv.conf /etc/resolv.conf
```

### Download a WireGuard Config

From ProtonVPN:

```text
Account
→ Downloads
→ WireGuard
→ GNU/Linux
→ Free Servers
→ Create
```

### Move the Config

```bash
sudo mv ~/Downloads/name.conf /etc/wireguard/proton.conf
```

### Connect

```bash
sudo wg-quick up proton
```

> **Important**
>
> The official `protonvpn` CLI requires NetworkManager.
>
> On `iwd + systemd-networkd` setups (including Omarchy), it may hang indefinitely at "Connecting".
>
> Use `wg-quick` directly instead.

---

# Verify the VPN Is Working

Check your public IP:

```bash
curl ifconfig.me
```

The returned IP should belong to ProtonVPN, not your ISP.

To see tunnel details:

```bash
sudo wg show
```

---

# Troubleshooting Cheatsheet

### VPN won't connect

Check:

```bash
sudo wg show
```

and

```bash
journalctl -xeu wg-quick@proton
```

---

### DNS isn't working

Refresh DNS:

```bash
sudo resolvconf -u
```

If needed, recreate the symlink:

```bash
sudo ln -sf /run/resolvconf/resolv.conf /etc/resolv.conf
```

---

### WireGuard module not loaded

```bash
sudo modprobe wireguard
```

Verify:

```bash
lsmod | grep wireguard
```

---

# Minimal Daily Workflow

Connect:

```bash
sudo wg-quick up proton
```

Verify:

```bash
curl ifconfig.me
```

Disconnect:

```bash
sudo wg-quick down proton
```

That's it.
