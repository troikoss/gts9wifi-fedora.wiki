# Fedora on the Samsung Galaxy Tab S9 Wi-Fi (SM-X710)

Mainline Linux (7.2-rc3 plus port patches) with a Fedora 44 userland on the
Galaxy Tab S9 Wi-Fi — `gts9wifi`, model `SM-X710`. The tablet boots from its
own Android boot chain into a Fedora root on the internal UFS storage; there
is no microSD requirement and no second-stage bootloader.

This wiki documents what works, what is known broken, and — most of all —
**what a porter of a different Android tablet can reuse**. The
[Porting Guide](Porting-Guide) is the transferable part; the
[Hardware Notes](Hardware-Notes) are the device-specific traps.

> This is a hobbyist port running on a device whose bootloader must be
> unlocked. Flashing **destroys Android's data** on the tablet. Read
> [Installation](Installation) before touching anything.

## Start here

| If you want to… | Read |
|---|---|
| Install Fedora on this tablet | [Installation](Installation) |
| Know what is broken right now | [Known Issues](Known-Issues) |
| Know what is still to be done | [TODO](TODO) |
| Port Linux to a *different* Android tablet | [Porting Guide](Porting-Guide) |
| Understand one subsystem's traps | [Hardware Notes](Hardware-Notes) |

## Hardware status

Verified on hardware end to end: cold start, GPU acceleration from first
probe, ambient-light sensing over D-Bus, password login.

| Area | Status |
|---|---|
| Display — 2560×1600 AMOLED, DSI + DSC | ✅ works; a cold-boot revive service runs automatically |
| Touchscreen | ✅ works, including double-tap-to-wake |
| S Pen digitizer | ⚠️ detected, but input behaves erratically |
| Fingerprint — under-display EgisTec EL721 | 📋 in progress — Linux half and the secure processor boot, but nothing loads the driver at boot and the TEE still reports `KEYMASTER_NOT_CONFIGURED` |
| Wi-Fi — QCA6490 / ath11k | ✅ works, including 5 GHz RX and cold start |
| Bluetooth | ✅ works; needs one extra reboot after flashing a boot bundle |
| Speakers — 4× CS35L45, plus DMIC capture | ✅ works, with speaker-protection DSP firmware loaded |
| Battery / charging — SM5714 + SM5440 | ✅ reaches 100 %; charging bypass on 25 W+ adapters is not implemented |
| USB gadget debug net, host mode, Type-C PD, docks | ✅ works |
| USB-C DisplayPort alt-mode | ✅ works, with a deferred-HPD workaround |
| GPU — Adreno 740 | ✅ works, with Samsung-signed zap/GMU firmware in the initramfs |
| Hardware video decode — iris / VPU 3.0 | ✅ the VPU decodes VP9, H.264 and HEVC; **only some applications can reach it** — see below |
| Power/volume keys, book-cover lid, suspend (s2idle) | ✅ works |
| Sensors — SSC: accelerometer, rotation vector, ambient light | ✅ works, including screen auto-rotate |
| Cameras — rear 13 MP HI1337 + DW9808 lens, front 12 MP HI1337 | ✅ both work; **manual focus only, there is no autofocus anywhere in this stack** |
| `/vendor` — the Android `super` partition (erofs) | ❌ not mounted; needs a `make-dynpart-mappings` equivalent |
| SELinux | permissive |

### Hardware video decode: reachable, but not by every player

The VPU is exposed as a **stateful V4L2 M2M** device with **no VA-API driver**,
so whether a program can use it depends on which decode API it speaks:

- **Works:** anything going through FFmpeg's `*_v4l2m2m` decoders — the
  `ffmpeg` CLI, and **mpv** with `--hwdec=v4l2m2m-copy` — and anything
  decoding through GStreamer, which includes **Epiphany** (WebKitGTK).
- **Software only:** **VLC**, **Firefox** and **Chromium/Vivaldi**. They decode
  through VA-API, VDPAU or a private decoder, none of which reach this VPU.

## Getting the images

The [Releases](https://github.com/nacht20-de/gts9wifi-fedora/releases) page
carries everything needed:

- **`rootfs-f44-gnome-…`** — the turnkey rootfs tarball: GNOME Workstation
  plus gdm, the device stack, all device firmware, and kernel modules matching
  the boot bundle. Default login is `fedora` / `fedora`.
- **`kernel-…-gts9wifi-…`** — the TWRP flash zip (boot bundle), the kernel RPM
  and the firmware payload asset.

CI artifacts also exist per successful Actions run.

## Repository layout

| Path | Contents |
|---|---|
| `rootfs/` | `build-rootfs.sh` (Fedora aarch64 rootfs build), `overlay/` (device services, mounts, udev rules, ALSA UCM), `mk-internal-storage.sh`, `mk-sd-card.sh` (rescue SD card, same root UUID), `fetch-local-assets.sh` (device firmware/modules/SSH key) |
| `kernel/` | `prepare.sh` + `kernel.spec` (kernel RPM), the port patches, out-of-tree drivers, board DTS and config fragment |
| `boot/` | `build-bundle.sh` (Android boot-image-v4 bundle), cmdline, bootconfig, dracut config, initramfs USB-net module |
| `specs/` | RPM specs carrying the vendored Samsung patches (hexagonrpcd, iio-sensor-proxy) |
| `tools/` | vendored AOSP `avbtool`/`mkbootimg`, TWRP zip packer and installer |

Device blobs are never committed. Everything the rootfs needs is either
extracted from the tablet's own stock partitions or fetched by
`rootfs/fetch-local-assets.sh` from a pinned source with a checksum.

## Building from source

Everything builds on native arm64 in GitHub Actions (`workflow_dispatch`):
**Fedora rootfs**, **Kernel build** (RPM + initramfs + bundle + TWRP zip) and
**Boot bundle** (fast path against a pinned released RPM).

Locally, the rootfs build needs an arm64 Fedora container:

```sh
./rootfs/fetch-local-assets.sh
podman run --rm -it -v "$PWD:/work:Z" -w /work quay.io/fedora/fedora:44 \
    ./rootfs/build-rootfs.sh
sudo ./rootfs/mk-sd-card.sh out/gts9wifi-fedora-44-rootfs.tar.gz /dev/sdX
```

`GTS9_USER` (default `fedora`) names the first-boot user.

## The one rule when updating

**A new boot bundle must be paired with its matching kernel RPM on the rootfs.**

```sh
sudo rpm -Uvh linux-gts9wifi-<ver>.aarch64.rpm
```

Every CI run signs its modules with a fresh ephemeral key, so mixing a new
`boot.img` with an older module tree fails with *Operation not permitted*.
Flashing the bundle and installing the RPM from the same release always
matches.

## Prior art

This port is not the only one for this device. Two sibling projects were read
while working on it, and both are worth looking at if you are porting a
Qualcomm Samsung tablet:

- **Azkali's gts9wifi work** — a mainline tree plus a firmware payload.
- **agcarbajo's port** — kernel and userspace subsystems.

Their approaches and the differences between the three ports are summarised in
the [Porting Guide](Porting-Guide).
