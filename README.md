# Live-migrate a running Ubuntu (UEFI) install to another disk, over SSH

These are my notes from moving a running Ubuntu server from a SATA SSD (`/dev/sda`) to an NVMe drive (`/dev/nvme0n1`) without a USB stick, without a monitor, and without taking the box down until the final reboot. It worked, and the old disk ended up as a nice `/mnt/data` volume.

Nothing here is magic. It is `rsync`, `chroot`, `grub-install` and `efibootmgr`. The value is in the order of the steps and the few gotchas that can lock you out of a headless machine.

## When you would want this

- You installed the OS on the SATA disk by accident, and the fast NVMe drive sits empty.
- The machine is remote or headless. No monitor, no keyboard, and no USB stick within reach.
- You want the boot to be testable and reversible. If the new disk does not boot, a power cycle should land you back on the old, working system.

Not covered: LVM, software RAID, LUKS, btrfs/ZFS roots, BIOS/legacy boot. This is a plain ext4 root on a GPT disk with UEFI. If your setup differs, the idea still holds but the commands will not.

## Placeholders used below

| Placeholder | Meaning |
|---|---|
| `/dev/sda` | Old disk (currently running the system) |
| `/dev/nvme0n1` | New, empty disk |
| `<NVME_ROOT_UUID>` | UUID of the new root filesystem (`/dev/nvme0n1p2`) |
| `<NVME_EFI_UUID>` | UUID of the new EFI partition (`/dev/nvme0n1p1`) |
| `<DATA_UUID>` | UUID of the old disk once it is reformatted as data |
| `<NVME_BOOT_NUM>` | Boot entry number (like `0003`) of the NVMe entry in `efibootmgr` |
| `<FALLBACK_BOOT_NUM>` | Boot entry number of the entry that boots the old disk |

Everything runs as root (`sudo -i`). Run it inside `tmux` or `screen`, so a dropped SSH session does not kill a long `rsync`.

**Double-check device names before every destructive command.** `lsblk -f` is your friend. Wiping the wrong disk over SSH is a bad afternoon.

## 1. Pre-flight checks

Confirm what you are running on right now:

```bash
findmnt /
findmnt /boot/efi
lsblk -f
```

You should see `/` on a partition of `/dev/sda` and `/boot/efi` on its small FAT32 partition. If `/home` or anything else is a separate partition, note it, you will need to handle it too.

Confirm you booted with UEFI (not legacy BIOS):

```bash
ls /sys/firmware/efi && echo "UEFI"
efibootmgr -v
```

If `/sys/firmware/efi` does not exist, stop. This guide does not apply.

Make sure the initramfs of your kernel can see NVMe. On a stock Ubuntu this is nearly always true, but it takes two seconds to check, and a kernel that cannot find its root disk is exactly the kind of failure you cannot fix remotely:

```bash
lsinitramfs /boot/initrd.img | grep -i nvme
```

You want to see `nvme` modules in the list. If the output is empty, check `MODULES=` in `/etc/initramfs-tools/initramfs.conf` (`most` is the default and is fine).

Check your swap, because you will recreate it later:

```bash
swapon --show
ls -lh /swap.img
```

Also check the new disk really is empty and that nothing is mounted from it:

```bash
lsblk -f /dev/nvme0n1
findmnt -S /dev/nvme0n1
```

## 2. Partition and format the NVMe

GPT with a 1 GiB FAT32 EFI partition and the rest as ext4:

```bash
parted -s /dev/nvme0n1 mklabel gpt
parted -s /dev/nvme0n1 mkpart ESP fat32 1MiB 1025MiB
parted -s /dev/nvme0n1 set 1 esp on
parted -s /dev/nvme0n1 mkpart root ext4 1025MiB 100%

mkfs.vfat -F32 -n EFI_NVME /dev/nvme0n1p1
mkfs.ext4 -L root_nvme /dev/nvme0n1p2
```

Use labels that differ from the old disk's labels, so nothing gets confused later.

Grab the UUIDs, you need them in a minute:

```bash
blkid /dev/nvme0n1p1 /dev/nvme0n1p2
```

Mount the new disk:

```bash
mkdir -p /mnt/new
mount /dev/nvme0n1p2 /mnt/new
mkdir -p /mnt/new/boot/efi
mount /dev/nvme0n1p1 /mnt/new/boot/efi
```

## 3. Copy the system with rsync (two passes)

### Pass 1: live

The system keeps running while this happens. Files that change during the copy will be fixed by pass 2.

```bash
rsync -aAXHx --numeric-ids --info=progress2 \
  --exclude='/dev/*' --exclude='/proc/*' --exclude='/sys/*' \
  --exclude='/tmp/*' --exclude='/run/*' --exclude='/mnt/*' \
  --exclude='/media/*' --exclude='/lost+found' --exclude='/swap.img' \
  / /mnt/new/
```

Notes on the flags:

- `-aAXH` keeps permissions, ACLs, xattrs and hard links. Do not drop these, a lot of system stuff depends on them.
- `-x` stays on the root filesystem. That means `/boot/efi` is not copied here (it is a separate mount), and neither is any other separate partition. If you have a separate `/home` or `/var`, run extra `rsync` commands for them.
- `--numeric-ids` avoids any user/group name mapping surprises.

This can take a while. Go get coffee.

### Pass 2: brief pause for a clean state

Anything with a database or heavy write activity (PostgreSQL, MySQL, Docker, queues) should be stopped for a moment, so the second pass copies a consistent state. Stop what you have, for example:

```bash
systemctl stop docker docker.socket postgresql
```

Then the quick second pass, with `--delete` so the copy matches the source:

```bash
rsync -aAXHx --numeric-ids --delete --info=progress2 \
  --exclude='/dev/*' --exclude='/proc/*' --exclude='/sys/*' \
  --exclude='/tmp/*' --exclude='/run/*' --exclude='/mnt/*' \
  --exclude='/media/*' --exclude='/lost+found' --exclude='/swap.img' \
  / /mnt/new/
```

Start the services again right after, the machine is still running on the old disk:

```bash
systemctl start postgresql docker
```

Careful: anything written to the old disk after this pass is not in the copy. If you have important writes happening, keep the services stopped until the cutover, or do one more quick pass right before the reboot.

### Copy the EFI partition contents too

`-x` skipped the ESP. Copy it separately (FAT does not support ownership or ACLs, so use plain flags):

```bash
rsync -rtv /boot/efi/ /mnt/new/boot/efi/
```

### Recreate the things we excluded

```bash
cd /mnt/new
mkdir -p dev proc sys tmp run mnt media
chmod 1777 tmp
```

Recreate the swap file with the same size as the old one (adjust `4G`):

```bash
fallocate -l 4G /mnt/new/swap.img
chmod 600 /mnt/new/swap.img
mkswap /mnt/new/swap.img
```

`lost+found` already exists on the new filesystem because `mkfs.ext4` made it.

## 4. Fix /etc/fstab on the new disk

The copied `fstab` still points at the old disk's UUIDs. Look at it:

```bash
cat /mnt/new/etc/fstab
blkid /dev/sda1 /dev/sda2 /dev/nvme0n1p1 /dev/nvme0n1p2
```

Replace the old UUIDs with the new ones (edit by hand or use `sed`):

```bash
sed -i 's/<OLD_ROOT_UUID>/<NVME_ROOT_UUID>/; s/<OLD_EFI_UUID>/<NVME_EFI_UUID>/' /mnt/new/etc/fstab
```

Then verify that **zero** old UUIDs remain. Do not skip this, it is the single most common reason for a failed first boot:

```bash
grep -E '<OLD_ROOT_UUID>|<OLD_EFI_UUID>' /mnt/new/etc/fstab && echo "STILL OLD UUIDS, FIX!" || echo "clean"
cat /mnt/new/etc/fstab
```

The swap line (`/swap.img none swap sw 0 0`) needs no change, since it is path-based.

## 5. Chroot in: initramfs and bootloader

Bind the pseudo-filesystems into the new tree and chroot:

```bash
for d in dev dev/pts proc sys run; do mount --bind /$d /mnt/new/$d; done
mount --bind /sys/firmware/efi/efivars /mnt/new/sys/firmware/efi/efivars
chroot /mnt/new /bin/bash
```

The `efivars` bind matters. Without it, `grub-install` cannot write NVRAM entries and will complain.

Inside the chroot:

```bash
update-initramfs -u -k all

grub-install --target=x86_64-efi --efi-directory=/boot/efi \
  --bootloader-id=ubuntu-nvme --recheck

update-grub
```

I use a different `--bootloader-id` (`ubuntu-nvme`) so the new bootloader lives in its own directory on the new ESP, `EFI/ubuntu-nvme/`, instead of reusing the name `ubuntu`.

Leave the chroot with `exit` when done. Leave the bind mounts for the next checks, or unmount them later.

### Verify the generated grub.cfg files

This is where you make 100% sure the new disk boots from itself and not from the old one. Look at the small stub on the ESP:

```bash
cat /mnt/new/boot/efi/EFI/ubuntu-nvme/grub.cfg
```

It should reference `<NVME_ROOT_UUID>` (it does a `search.fs_uuid` for the filesystem holding `/boot/grub`). And the main one:

```bash
grep -n 'root=UUID=' /mnt/new/boot/grub/grub.cfg | head
grep -c '<OLD_ROOT_UUID>' /mnt/new/boot/grub/grub.cfg
```

Every `root=UUID=` must be `<NVME_ROOT_UUID>`, and the second command must print `0`. If the old UUID shows up, `update-grub` probably ran without the chroot being set up properly (check the bind mounts, especially `/dev` and `/proc`), or `/etc/default/grub` has something hardcoded. Fix it and run `update-grub` again.

## 6. The NVRAM gotcha (read this before rebooting)

`grub-install` writes a boot entry into the firmware's NVRAM. On my machine it **overwrote/repointed the existing `Ubuntu` entry** instead of leaving it alone. The result was that the "old" entry also pointed at the NVMe, so there was no fallback to the old disk at all. If the new disk had failed to boot, I would have been locked out of a headless box.

So look at the entries now, from the real system (not the chroot):

```bash
efibootmgr -v
```

For every entry, check which disk/partition (the `HD(...)` GUID) it points to. Match them against `blkid` / `lsblk -o NAME,PARTUUID`. You want:

- one entry that clearly boots the **old SATA** ESP (your safety net)
- one entry that clearly boots the **new NVMe** ESP (`ubuntu-nvme`)

If the old entry got repointed, add an explicit fallback entry for the old disk. Check the loader path on the old ESP first:

```bash
ls /boot/efi/EFI/ubuntu/
```

Then create the entry (adjust the disk, partition number and loader file, `shimx64.efi` is the usual one with Secure Boot, `grubx64.efi` otherwise):

```bash
efibootmgr -c -d /dev/sda -p 1 -L "ubuntu-sata-fallback" -l '\EFI\ubuntu\shimx64.efi'
```

Note the new entry's number, that is `<FALLBACK_BOOT_NUM>`. Now set the boot order with the **fallback first**:

```bash
efibootmgr -o <FALLBACK_BOOT_NUM>,<NVME_BOOT_NUM>
```

(If there are other entries you care about, keep them at the end of the list. `efibootmgr -v` shows the current `BootOrder`.)

Why fallback first? Because we will now use `BootNext` to test the NVMe only once.

## 7. Test the NVMe boot, one time only

```bash
efibootmgr --bootnext <NVME_BOOT_NUM>
efibootmgr    # confirm "BootNext: <NVME_BOOT_NUM>" is shown
sync
reboot
```

`BootNext` is a one-shot: the firmware tries that entry on the next boot only, and then forgets it. If the NVMe boot hangs, panics, or never shows up on the network, you power cycle the machine, and it goes back to the first entry in `BootOrder`, which is the old, working disk. No monitor needed.

Give it a few minutes, then SSH back in. Verify you are really running from the NVMe:

```bash
df -h / /boot/efi
findmnt /
efibootmgr
```

`/` and `/boot/efi` must be on `/dev/nvme0n1p2` and `/dev/nvme0n1p1`. `efibootmgr` should report `BootCurrent` as `<NVME_BOOT_NUM>`.

Also check `systemctl --failed`, `swapon --show`, and that your services came up. Let it run for a while before you do anything destructive.

**Do not continue to phase 2 until you are happy with this.** The old disk is still your safety net.

## 8. Phase 2: make the NVMe permanent and reuse the old disk

Only continue when the NVMe boot is verified and stable.

### Promote NVMe to first in BootOrder

```bash
efibootmgr -o <NVME_BOOT_NUM>,<FALLBACK_BOOT_NUM>
```

### Sync the fallback grub.cfg on the new ESP

Remember that we copied the old ESP over. That means `EFI/ubuntu/grub.cfg` on the new ESP is still the old stub, pointing at the old root UUID. If the firmware ever falls back to an entry using that directory, it would look for a disk you are about to wipe. Copy the correct stub over it:

```bash
cp /boot/efi/EFI/ubuntu-nvme/grub.cfg /boot/efi/EFI/ubuntu/grub.cfg
```

If you also have `/boot/efi/EFI/BOOT/` with a `grub.cfg` in it, do the same there.

### Wipe the old SATA drive

Re-check that nothing from it is mounted and you are targeting the right device:

```bash
lsblk -f
findmnt -S /dev/sda1
findmnt -S /dev/sda2
swapon --show
```

If you created the fallback boot entry, remove it now, since its disk is about to disappear:

```bash
efibootmgr -b <FALLBACK_BOOT_NUM> -B
```

Wipe and repartition (this destroys everything on `/dev/sda`):

```bash
wipefs -a /dev/sda1 /dev/sda2    # adjust to your partitions
wipefs -a /dev/sda
parted -s /dev/sda mklabel gpt
parted -s /dev/sda mkpart data ext4 1MiB 100%
mkfs.ext4 -m 1 -L data /dev/sda1
blkid /dev/sda1
```

`-m 1` lowers the reserved blocks from the default 5% to 1%. On a pure data disk you do not need a big reserve for root.

### Mount it persistently at /mnt/data

```bash
mkdir -p /mnt/data
chattr +i /mnt/data       # optional, see the note below
```

Add a line to `/etc/fstab`, by UUID:

```
UUID=<DATA_UUID>  /mnt/data  ext4  defaults,noatime,nofail  0  2
```

Then:

```bash
systemctl daemon-reload
mount -a
findmnt --verify
df -h /mnt/data
```

`findmnt --verify` catches typos in `fstab` before the next reboot does.

### Clean up stale GRUB entries

`update-grub` may still list the old OS from the time the old disk was bootable (via `os-prober`). Run it again now that the old disk is wiped:

```bash
update-grub
grep -c menuentry /boot/grub/grub.cfg
```

### Notes

**`nofail` and scripts.** With `nofail`, the machine still boots if the data disk is missing or dead, which is what you want on a headless box. The downside: `/mnt/data` is then just an empty directory on the root filesystem, and a backup job or app can happily write into it and fill your NVMe. So in scripts, check first:

```bash
mountpoint -q /mnt/data || { echo "/mnt/data is not mounted" >&2; exit 1; }
```

The `chattr +i /mnt/data` I did above is a cheap extra guard. While the disk is not mounted, nobody can create files in that empty directory. Once the disk is mounted, the immutable flag on the underlying directory is hidden and does not matter.

**Slow boot with Wi-Fi.** If NetworkManager manages your networking and the ethernet port is unplugged, `systemd-networkd-wait-online.service` can sit there for up to two minutes waiting for a link that never comes. If that is you:

```bash
systemctl disable systemd-networkd-wait-online.service
```

(Only do this if you actually use NetworkManager. If networkd handles your network, leave it.)

## Quick recap

1. Pre-flight: UEFI, mounts, nvme in initramfs, swap size.
2. Partition and format the NVMe (1 GiB FAT32 ESP + ext4).
3. `rsync` twice (live, then with services paused), copy the ESP, recreate swap and empty mountpoints.
4. Fix `fstab`, confirm no old UUIDs.
5. Chroot: `update-initramfs`, `grub-install`, `update-grub`. Check `root=UUID=` in both `grub.cfg` files.
6. Check `efibootmgr -v`. Make sure a working entry for the old disk still exists, and it is first in `BootOrder`.
7. `efibootmgr --bootnext <NVME_BOOT_NUM>` and reboot. Verify with `df -h / /boot/efi`.
8. Only then: NVMe first in `BootOrder`, fix the fallback `grub.cfg`, wipe the old disk, mount it at `/mnt/data` with `nofail`.

## Disclaimer

This worked for me on a plain Ubuntu server. It is not a product, and there is no warranty. Take a backup of anything you care about before you start, and read each command before you paste it. These commands wipe disks.
