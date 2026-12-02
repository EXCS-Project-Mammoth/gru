# EXCS Mammoth Gru

Gru is the head node. It network-boots the minion Pi 5s into a small Debian
system that runs entirely from their RAM: nothing on the minions' disks, nothing
mounted from gru after boot, every reboot starts clean.

This repo is checked out at `/` on gru, so each file here sits at its real path
(`etc/dnsmasq.conf` is `/etc/dnsmasq.conf`). `.gitignore` ignores everything
else on the system. A new file in a subfolder needs `git add -f <PATH>` once.

## Status of this branch (`ramboot`)

This branch is not merged yet. While testing it, use the branch names instead
of `main` in the steps below: `git checkout -f ramboot` for this repo and
`git clone -b ramboot-fixes ...` for the scripts repo. Do **not** check out
`main` on a fresh card: it still tracks an old `/etc/fstab` that stops the card
booting.

Tested on a fresh Pi 5 (`gru2`, Raspberry Pi OS Lite trixie) on 2026-12-01:

| Step | Result |
|---|---|
| 1-2. Flash, static IP 192.168.1.186 | Works. The static IP is needed before anything else: without it the Pi had no route to the internet. |
| 3. Check out the repo at `/` | Works. |
| 4. `gru-setup` | Works. dnsmasq came up serving DHCP (port 67) and TFTP (port 69). It also upgraded the kernel (6.18.60 to 6.18.65); gru2 has not been rebooted since. |
| 5. `init-minion-image.sh --lock-root` | Started, then interrupted during the debootstrap download (about 15 minutes in, no errors). **Not finished.** |
| 6. `build-ramboot-initramfs`, `promote-ramboot` | **Not run yet** on a fresh gru. |
| 7. Booting a minion | **Not tested.** |

To carry on from where gru2 was left:

```sh
sudo -i
pkill -f '[d]ebootstrap --arch'          # in case the interrupted build is still running
rm -rf /var/tmp/minion-rootfs            # partial rootfs from the interrupted build
git -C /root/scripts pull
/root/scripts/init-minion-image.sh --lock-root /var/tmp/minion-rootfs
build-ramboot-initramfs
promote-ramboot
```

Things that have never been tried and are the first suspects if a minion does
not boot:

- `promote-ramboot` and `gru-setup` are new code (the original
  `setup-ramboot.sh` was lost), not copies from the old gru.
- A `/srv/tftpboot` holding only `config.txt`, `cmdline.txt`, the kernel,
  initramfs, DTBs and overlays. The old gru's also held a full copy of a Pi OS
  boot partition.
- `etc/initramfs-tools-ramboot/initramfs.conf` was rebuilt from its values;
  on the old gru it was probably a symlink to gru's own config.

gru2 is a DHCP server for the whole 192.168.1.0/24 segment as soon as it is
powered on (dnsmasq is enabled). The router at 192.168.1.1 also hands out
addresses on that segment.

## How a minion boots

1. The minion's EEPROM bootloader asks for DHCP. **dnsmasq** on gru
   (`/etc/dnsmasq.conf`) gives it a fixed IP and hostname by MAC
   (`dhcp-host=` lines) and points it at gru's TFTP server.
2. It downloads `config.txt`, `cmdline.txt`, `kernel_2712.img`,
   `initramfs_2712` and the `bcm2712*.dtb` device tree from `/srv/tftpboot`.
   `auto_initramfs=1` in `config.txt` makes the firmware load the initramfs.
3. The minion OS (`node.squashfs`) is **inside** `initramfs_2712`, so after
   TFTP everything the minion needs is in its RAM.
4. `cmdline.txt` says `boot=ramboot`, which runs
   `/etc/initramfs-tools-ramboot/scripts/ramboot` inside the initramfs. It
   mounts the squashfs read-only, puts a tmpfs (50 % of RAM) over it with
   overlayfs so `/` is writable, copies the hostname and DNS from the kernel's
   DHCP lease into it, and hands over to systemd.

The pieces on gru:

| Path | What it is |
|---|---|
| `/srv/squashfs/node.squashfs` | Minion OS image, made by `init-minion-image.sh` ([scripts repo](https://github.com/EXCS-Project-Mammoth/scripts)) |
| `/etc/initramfs-tools-ramboot/` | initramfs-tools config for the **minion** initramfs (gru's own stays in `/etc/initramfs-tools`) |
| `/usr/local/sbin/build-ramboot-initramfs` | Builds kernel + initramfs (with the squashfs) + DTBs + overlays into `/srv/images/ramboot/` |
| `/usr/local/sbin/promote-ramboot` | Copies that build into `/srv/tftpboot`; `--rollback` restores the previous one |
| `/usr/local/sbin/gru-setup` | Installs packages, creates `/srv`, enables dnsmasq |

## Setting up gru from scratch

Gru must be a **Raspberry Pi 5 running Raspberry Pi OS Lite 64-bit (trixie)**.
Not plain Debian or Ubuntu: the minion initramfs is built from gru's own
Raspberry Pi kernel (`linux-image-rpi-2712`), modules and busybox.

1. Flash Raspberry Pi OS Lite 64-bit, set a user and enable SSH in Raspberry
   Pi Imager, boot it on gru's wired network.
2. Give gru its static address (the dnsmasq DHCP range stops at .180 so it
   never hands this out):
   ```sh
   sudo nmcli con mod "Wired connection 1" ipv4.method manual \
     ipv4.addresses 192.168.1.186/24 ipv4.gateway 192.168.1.1 ipv4.dns 1.1.1.1
   sudo nmcli con up "Wired connection 1"
   ```
3. Check this repo out at `/`:
   ```sh
   sudo -i
   apt update && apt install -y git
   cd /
   git init
   git remote add origin https://github.com/EXCS-Project-Mammoth/gru.git
   git fetch
   git checkout -f main
   ```
   This overwrites `/etc/ssh/sshd_config` (public keys + `ca.pub` user
   certificates). Check you can still SSH in from a second terminal before
   closing the first.
4. Run the setup:
   ```sh
   gru-setup
   ```
5. Build the minion image into `/srv/squashfs/node.squashfs`:
   ```sh
   git clone https://github.com/EXCS-Project-Mammoth/scripts.git /root/scripts
   /root/scripts/init-minion-image.sh --lock-root /var/tmp/minion-rootfs
   ```
   It writes `/srv/squashfs/node.squashfs`. `--lock-root` means no root
   password (SSH key only); leave it off to be asked for one. The download
   can take 20 minutes or more on a slow link.
6. Build and serve the boot files:
   ```sh
   build-ramboot-initramfs
   promote-ramboot
   ```
7. Power on the minions.

### Minions

Each minion's EEPROM must include network boot (`2`) in its boot order, e.g.
`BOOT_ORDER=0xf21` (SD card, then network). Set it once per minion with
`sudo rpi-eeprom-config --edit` while it is booted from an SD card.

To add a minion: add a `dhcp-host=<MAC>,<IP>,<hostname>,infinite` line to
`/etc/dnsmasq.conf` and `systemctl restart dnsmasq`.

## Updating the minion OS

```sh
rm -rf /var/tmp/minion-rootfs                               # the script wants an empty dir
/root/scripts/init-minion-image.sh --lock-root /var/tmp/minion-rootfs   # new node.squashfs
build-ramboot-initramfs                                     # stage
promote-ramboot                                             # serve
# reboot the minions
```

If the new image does not boot: `promote-ramboot --rollback`.

After a kernel upgrade on gru, run `build-ramboot-initramfs` and
`promote-ramboot` again so the minions get the matching kernel and modules.

## Optional: Cloudflare tunnel, Prometheus, Grafana

The apt sources for these are in `etc/apt/sources.list.d/`, but a fresh OS
does not have their signing keys, so `apt update` complains about both until
you add them (`gru-setup` carries on regardless):

```sh
mkdir -p --mode=0755 /usr/share/keyrings /etc/apt/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-public-v2.gpg \
  -o /usr/share/keyrings/cloudflare-public-v2.gpg
curl -fsSL https://apt.grafana.com/gpg.key | gpg --dearmor -o /etc/apt/keyrings/grafana.gpg
apt update
apt install -y cloudflared prometheus prometheus-node-exporter grafana
```

For the tunnel, put the token in a file that is **not** in this (public) repo:

```sh
mkdir -p /etc/cloudflared
echo 'TUNNEL_TOKEN=<token>' > /etc/cloudflared/tunnel.env
chmod 600 /etc/cloudflared/tunnel.env
systemctl enable --now cloudflared cloudflared-update.timer
```

## Notes

- `/srv` is just a directory on gru's own rootfs - the boot files there
  (`tftpboot`, `squashfs`, `images`) are small and all generated at runtime by
  the scripts. No external disk is involved. Only
  `srv/tftpboot/{cmdline,config}.txt` are tracked in git; everything else under
  `/srv` is produced by `init-minion-image.sh`, `build-ramboot-initramfs` and
  `promote-ramboot`. To put `/srv` on a separate USB disk instead, add an fstab
  line for it and re-add the dnsmasq wait-for-srv drop-in (see git history).
- `/etc/fstab` is not tracked (it held the old SD card's partition IDs, which
  stop a freshly flashed card from booting).
- `/etc/exports` (the old NFS-root setup) is kept for reference but nothing
  needs NFS any more and `gru-setup` does not install an NFS server.
