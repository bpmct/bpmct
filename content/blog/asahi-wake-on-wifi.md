---
title: "Wake-on-Wi-Fi on an M2 MacBook Pro running Asahi Linux"
date: "2026-12-13"
category: "Tinkering Notes"
description: "Getting a sleeping Asahi Linux MacBook to wake up from Moonlight's \"Wake PC\" button."
---

# Wake-on-Wi-Fi on an M2 MacBook Pro running Asahi Linux

I've been using an M2 Pro MacBook Pro running Fedora Asahi Remix as a game streaming host: Sunshine on the Mac, Moonlight on a Steam Link in the living room. It works great, except the Mac had to stay awake 24/7, because nothing could wake it back up from sleep.

I got Wake-on-Wi-Fi working, which isn't supported on Asahi today, so I figured I'd document my findings in hope that they're useful to others. Now the Mac sleeps after 30 minutes idle, and hitting **Wake PC** in Moonlight brings it back in about 5 seconds.

## Methodology

My setup:

- M2 Pro MacBook Pro running Fedora Asahi Remix 44 (KDE)
- [Sunshine](https://github.com/LizardByte/Sunshine) on the Mac, Moonlight on a Steam Link
- A USB-C Ethernet adapter for streaming, with Wi-Fi still connected

Here's the Wi-Fi hardware:

```text
$ lspci -nn | grep -i network
01:00.0 Network controller [0280]: Broadcom Inc. and subsidiaries BCM4388 802.11ax Dual Band Wireless LAN Controller [14e4:4434] (rev 04)
01:00.1 Network controller [0280]: Broadcom Inc. and subsidiaries BCM4388 Bluetooth Controller [14e4:5f72] (rev 04)
```

## Why it doesn't just work

- The BCM4388 firmware doesn't have the `wowl` feature, so `iw phy ... wowlan enable` fails.
- The Wi-Fi chip doesn't wake the Mac over PCIe. It uses a separate wire, `WL_HOST_WAKE`, which goes to GPIO pin 228. Apple's device tree lists that pin, Asahi's doesn't.
- The firmware only uses that wire when the NVRAM has `host_wake_opt=1` (Apple ships `0`) **and** the PCIe link is actually down while the chip stays powered. That's what macOS does before it sleeps.

I also tried two other wake paths, and neither works on Asahi right now. A USB-C Ethernet adapter with Wake-on-LAN doesn't wake it, and neither does a USB keyboard. I tested the keyboard with an ESP32-S3 pretending to be one. The USB port stays powered and the wake signal gets sent, but the USB controller never wakes the system. The built-in keyboard doesn't wake it either; only the power button and the lid do.

So I patched `brcmfmac` to do what macOS does: set up magic-packet filters, drop the PCIe link right before sleep, listen on GPIO 228, and bring the link back on resume.

The part that cost me a few hard resets: Bluetooth sits on the same chip and the same PCIe link. If Bluetooth is still suspending when the link goes down, the whole machine locks up. The patch tells the kernel to always suspend Bluetooth before Wi-Fi.

## Setup

**DISCLAIMER:** Proceed at your own risk. This is a patched kernel driver on one specific machine (M2 Pro, BCM4388), and the patch hard-codes the PCIe port address for it. It worked for me, but a mistake can hang the machine on sleep.

You'll need `kernel-devel` for your running kernel, plus the `brcmfmac` source for that same kernel (from the Fedora Asahi kernel source RPM or the matching [AsahiLinux/linux](https://github.com/AsahiLinux/linux) tag).

### 1. Build the patched driver

Grab [brcmfmac-wowlan.patch](/files/asahi-wowlan/brcmfmac-wowlan.patch), then:

```bash
cd linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac
patch -p1 < brcmfmac-wowlan.patch
make -C /usr/src/kernels/$(uname -r) M=$PWD CONFIG_BRCMFMAC=m modules
sudo install -D -m644 brcmfmac.ko /lib/modules/$(uname -r)/updates/brcmfmac.ko
sudo depmod -a && sudo restorecon -R /lib/modules/$(uname -r)/updates
```

This only applies to the current kernel. After a kernel update you're back on the stock driver (no wake, but nothing breaks) until you rebuild.

### 2. Driver options

Create `/etc/modprobe.d/brcmfmac-wowlan.conf`:

```text
options brcmfmac wowl_hostwake=1 wowl_hostwake_d0=1 wowl_hostwake_perst=1 wowl_extra_mac=<your-ethernet-adapter-mac>
```

`wowl_extra_mac` is optional. If you stream over Ethernet, Sunshine reports the Ethernet adapter's MAC, so that's what Moonlight puts in its wake packet. This option makes Wi-Fi wake for that MAC too.

### 3. Turn on host wake in the NVRAM

Asahi rebuilds its vendor firmware folder on every boot, so I made a patched copy instead and pointed the kernel at it:

```bash
sudo mkdir -p /usr/local/lib/wowlan/fw/brcm
for f in /lib/firmware/vendor/brcm/*.txt; do
  grep -q '^host_wake_opt=0' "$f" &&
    sed 's/^host_wake_opt=0$/host_wake_opt=1/' "$f" | sudo tee /usr/local/lib/wowlan/fw/brcm/$(basename "$f") >/dev/null
done
sudo grubby --update-kernel=/boot/vmlinuz-$(uname -r) --args="firmware_class.path=/usr/local/lib/wowlan/fw"
```

Lesson learned: I first ran this from a systemd unit ordered "before udev, after local filesystems". That deadlocks the boot and drops you into emergency mode with a locked root account. If you want it to run on every boot, use a plain `oneshot` service with `WantedBy=multi-user.target`.

### 4. Sleep hook

`/usr/lib/systemd/system-sleep/wowlan` (make it executable):

```bash
#!/bin/sh
BT=0000:01:00.1
DRV=/sys/bus/pci/drivers/hci_bcm4377
[ -e /sys/module/brcmfmac/parameters/wowl_hostwake_perst ] || exit 0
case "$1" in
pre)
  for p in $(iw dev | awk '/wiphy/{print $2}'); do iw phy phy$p wowlan enable magic-packet; done
  [ -e $DRV/$BT ] && echo $BT > $DRV/unbind && touch /run/wowlan-bt-unbound
  ;;
post)
  loginctl unlock-sessions
  [ -e /run/wowlan-bt-unbound ] && echo $BT > $DRV/bind && rm -f /run/wowlan-bt-unbound
  ;;
esac
```

This arms Wake-on-WLAN, turns Bluetooth off for the sleep, and unlocks the session on wake. That last part matters, because you can't type a password with a controller.

### 5. NetworkManager

```bash
sudo nmcli c modify <your-wifi-connection> 802-11-wireless.wake-on-wlan magic
```

This also stops NetworkManager from disconnecting Wi-Fi when the Mac goes to sleep.

### 6. KDE settings

- Lid close action: do nothing
- On AC: sleep after 30 minutes idle
- Screen locking: off after waking and after idle
- Autologin on, so Sunshine is running after a reboot

Reboot once and you're set.

## Testing it

```bash
sudo systemctl suspend
```

Then hit **Wake PC** in Moonlight, or send a magic packet from another machine (`wakeonlan <mac>`). `journalctl -k` afterwards should show:

```text
host-wake: BT fn quiet after ~0 ms
host-wake: PERST# asserted, link going down
host-wake gpio: 1 edge(s) while armed
```

## Helpful resources

- [Asahi Linux GPIO docs](https://asahilinux.org/docs/hw/soc/gpio/): where the Wi-Fi wake pin's configuration matched up
- [AsahiLinux/linux](https://github.com/AsahiLinux/linux): kernel source for the `brcmfmac` driver

## Next steps

I'd like to clean the patch up (it still has the debug hooks I used for testing) and see if any of it is upstreamable. I'd also like to make it survive kernel updates without a manual rebuild.
