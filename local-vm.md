## Setting up QEMU + virt-manager (my setup, no autostart)

This is just my own note so I can redo the same setup on my PC later. Same stack, same way - nothing running on boot.

What I run:

- KVM
- QEMU (`qemu-base`, not full)
- libvirt
- virt-manager

I only ssh into linux VMs, no Windows, no USB passthrough, no 3D stuff. So `qemu-base` is enough for me.

---

### 1. Check virtualization is on in BIOS

```bash
lscpu | grep Virtualization
```

On my machine it shows:

```
Virtualization: VT-x
```

If this shows nothing, go enable VT-x / AMD-V in BIOS first. No point going ahead without that.

### 2. Install packages

```bash
sudo pacman -S qemu-base libvirt virt-manager dnsmasq edk2-ovmf
```

What that gave me this time:

- `qemu-base 11.1.1-4` - core hypervisor, 236MB, enough for headless linux VMs
- `libvirt 1:12.8.0-1` - manages the VMs
- `virt-manager 5.1.0-4` - gui when I need it
- `dnsmasq 2.93-1` - NAT for the default `virbr0` network
- `edk2-ovmf 202608-1` - UEFI firmware, keeps modern distros happy

`iptables-nft` was already there, didn't need to install it separately.

> If you need Windows 11, USB passthrough, audio, 3D accel, or non-x86 stuff, swap `qemu-base` for `qemu-full` (around 1.1GB). I don't, so I stick with base.

### 3. Add my user to libvirt group

```bash
sudo usermod -aG libvirt $USER
```

Then reboot. No way around it, group won't apply until you log back in. Check with:

```bash
groups
# abi : abi wheel storage video docker libvirt
```

I didn't bother with the `kvm` group - `/dev/kvm` is `666` on Arch anyway so it works fine with just `libvirt`.

### 4. Keep it OFF on boot - this is on purpose

I don't want libvirt running every time I turn the computer on. I only start it when I actually need a VM.

So I make sure it's disabled:

```bash
sudo systemctl disable --now libvirtd
sudo systemctl disable libvirtd.socket libvirtd-admin.socket libvirtd-ro.socket
```

Verify - after a reboot this is what I should see:

```bash
systemctl is-enabled libvirtd
# disabled

systemctl is-active libvirtd
# inactive
```

And this error is normal, means everything is off:

```bash
virsh net-list --all
# error: failed to connect to the hypervisor
```

That's exactly how I keep my system.

### 5. Default network - leave autostart on

I left the `default` network on autostart:

```bash
sudo systemctl start libvirtd
sudo virsh net-autostart default
sudo virsh net-start default
sudo virsh net-info default
```

Mine looks like this:

```
Name:           default
UUID:           344362d4-5959-4402-9949-e468d45ff3dc
Active:         yes
Persistent:     yes
Autostart:      yes
Bridge:         virbr0
```

Reason: libvirtd itself still won't start on boot, so nothing runs. But once I manually start libvirtd, the `virbr0` network comes up by itself. One less command to type.

If you want full manual too, do:

```bash
sudo virsh net-autostart --disable default
```

Then you'd have to do `net-start` every time by hand. I didn't do that.

### 6. How I actually use it day to day

Start when I need a VM:

```bash
sudo systemctl start libvirtd
```

Stop when I'm done:

```bash
sudo systemctl stop libvirtd libvirtd.socket libvirtd-admin.socket libvirtd-ro.socket
```

That second part matters - just `stop libvirtd` leaves the sockets active. Stopping the sockets too puts it back to fully off, same as after boot.

Check it's really off:

```bash
systemctl is-active libvirtd
# inactive
```
