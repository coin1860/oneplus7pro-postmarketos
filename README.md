# OnePlus 7 Pro (guacamole) — postmarketOS / Nura: 4-lane DisplayPort + Iris VPU video decode

My patches and notes for running **postmarketOS (Nura)** on the **OnePlus 7 Pro (GM1910 / `guacamole`)**, as an add-on to the existing bring-up repository
[`emilyastranova/guacamole_nura`](https://github.com/emilyastranova/guacamole_nura).
No images, firmware blobs or rootfs are stored here — only the source delta (kernel patches, DTS, config) and build/flash instructions, so the same setup can be rebuilt from source.

## What this adds over `guacamole_nura` (main @ `70e6dd1`, kernel r33)

| Feature | Where | Status |
| :--- | :--- | :--- |
| **4-lane USB-C DisplayPort Alt Mode** (4K60, ultrawide 3440x1440@144) | kernel patches `0052`-`0055` (Linux 6.18 qmp-combo typec mux backport) + DTS | verified: `dp_debug` shows `num_lanes = 4`; 3840x2160@60 and 3440x1440@144 both work (Xiaomi 1st-gen USB-C → Mini DP adapter, HBR3 link rate advertised in DTS) |
| **SM8150 Iris1 (VPU1) hardware video decode** — H.264, HEVC Main/Main10, VP9 P0/P2, VP8 | kernel patch `0056` + DTS `video-codec@aa00000` node + userspace [`CFM880/iris-vaapi`](https://github.com/CFM880/iris-vaapi) | verified: `vainfo` (vpu-vaapi 0.2.0), `ffmpeg -hwaccel vaapi`, Chromium H.264/VP9 hardware decode |
| **4.0 V charge cap** (battery health) | DTS `constant-charge-voltage-max-microvolt = <4000000>` | verified battery voltage ~4.0 V under charge |
| Kernel package | `linux-postmarketos-qcom-sm8150` `pkgrel` 33 → **35** (`pkgver` stays `6.17.0`, `uname -r` stays `6.17.0-sm8150`) | builds ~2 min with ccache |
| Rootfs config for the VPU | `rootfs/99-qcom-iris.conf`, `rootfs/99-qcom-iris-dmaheap.rules`, firmware from the phone's own `modem_b` partition | see [docs/iris-decode.md](docs/iris-decode.md) |

## Repository layout

```
kernel/    APKBUILD (r35) + kernel patches 0052..0056 to drop into
           guacamole_nura's device/testing/linux-postmarketos-qcom-sm8150/
dts/       base_guacamole_working.dts (final, with 4-lane DP + Iris + 4.0 V)
           base_guacamole_working.dts.diff (the exact diff vs guacamole_nura)
rootfs/    99-qcom-iris.conf, 99-qcom-iris-dmaheap.rules
docs/      4lane-dp.md  — 4-lane DisplayPort testing/usage notes
           iris-decode.md — Iris VPU userspace setup + firmware extraction + test commands
```

## Build

Start from [`emilyastranova/guacamole_nura`](https://github.com/emilyastranova/guacamole_nura) and follow its bring-up docs to get the base Nura install on the phone (`guacamole_nura` `main` @ `70e6dd1`, kernel r33). Then apply the delta from this repository:

1. **Kernel patches.** Copy `kernel/0052..0056*.patch` into the kernel package directory and replace its `APKBUILD` with `kernel/APKBUILD` (bumps `pkgrel` 33 → 35, adds the five patches to `source=` and their sha512sums).

   ```sh
   PKG=device/testing/linux-postmarketos-qcom-sm8150
   cp kernel/0052-*.patch kernel/0053-*.patch kernel/0054-*.patch \
      kernel/0055-*.patch kernel/0056-*.patch "$PKG/"
   cp kernel/APKBUILD "$PKG/APKBUILD"
   ```

   Then copy the package dir to the pmaports checkout used by `pmbootstrap` (guacamole_nura's `CLAUDE.md` describes the exact path and the `pmbootstrap checksum` / `build` flow) and run:

   ```sh
   pmbootstrap checksum linux-postmarketos-qcom-sm8150
   pmbootstrap build --force linux-postmarketos-qcom-sm8150
   ```

   The resulting `linux-postmarketos-qcom-sm8150-6.17.0-r35.apk` contains `boot/vmlinuz` (kernel) and `lib/modules/6.17.0-sm8150` (the only module that changed is `qcom-iris.ko`).

2. **Device tree.** Replace `base_guacamole_working.dts` in the guacamole_nura workspace with `dts/base_guacamole_working.dts` (or apply `dts/base_guacamole_working.dts.diff` on top of the upstream file).

3. **boot.img.** Use guacamole_nura's `scripts/build_bootimg.sh` with the freshly built kernel package extracted to `KERNEL_DIR` and the existing `initramfs` (the script runs its `scripts/patch_dtb.py` on the DTS, packs with `mkbootimg` header v2 and appends the AVB hash footer):

   ```sh
   KERNEL_DIR=<extracted 6.17.0-r35 kernel package> \
   INITRAMFS=<initramfs from the pmbootstrap chroot> \
   ./scripts/build_bootimg.sh
   ```

4. **Flash.** `fastboot boot build/boot.img` first (non-destructive, returns to the old kernel on reboot), then `fastboot flash boot_b build/boot.img`. Only `boot_b` — never `boot_a`, `userdata` or a relock.

5. **Iris userspace + firmware** (rootfs, can be done before or after flashing): follow [docs/iris-decode.md](docs/iris-decode.md).

## Notes / gotchas

- The 4-lane DP link was tested with the **Xiaomi 1st-gen USB-C → Mini DP adapter** (ZJQ02TM; it has two USB-A ports, though they do not work on this phone) and reached 4 lanes, 4K60 and 3440x1440@144. Some docks/hubs negotiate pin assignment D (2 lanes) and stay at 1080p/1440p — check `pin_assignment` and `dp_debug` if a cable/adapter underperforms; a DP 1.4 / HBR3 rated cable is needed for 144 Hz.
- On this kernel/KWin combo, **disabling the internal DSI output** (`output.DSI-1.disable`) while DP is active can leave the external monitor blue/no picture even though `dp_debug` and screenshots look fine. Keep DSI enabled and set its brightness to 0 + black wallpaper instead.
- DisplayPort audio is **not** available (ADSP has no HDMI/DP AFE port); sound goes through the phone speaker.
- Iris firmware: use the `venus.*` files from the phone's own `modem_b` partition. The Xiaomi Pad 5 `venus.mbn` from `nabu-iris` is rejected by this device's TrustZone (`qcom_scm_pas_init_image` returns `-22`).
- Adding the Iris node requires a few extra DTS phandles (`videocc`, `venus_mem`, an rpmhpd OPP); those are in `dts/base_guacamole_working.dts.diff`.
- The `0056` patch is the `nabu-iris` iris driver overlay adapted to 6.17 (`v4l2_fh_add` 1-arg signature) plus `videocc-sm8150.c`.

## Credits / references

- Base bring-up: [`emilyastranova/guacamole_nura`](https://github.com/emilyastranova/guacamole_nura) (GPL-3.0; `dts/` and docs derive from it)
- Kernel tree: `gitlab.com/sm8150-mainline/linux` tag `v6.17.0-sm8150`
- 4-lane DP kernel commits (Linux 6.18): `5daf1bbc73e2`, `86390472554b`, `dd331112c0ad`, `896277138c13` (Konrad Dybcio / Neil Armstrong)
- Iris kernel driver + userspace: [`CFM880/nabu-iris`](https://github.com/CFM880/nabu-iris), [`CFM880/iris-vaapi`](https://github.com/CFM880/iris-vaapi)
- Kernel patches are GPL-2.0; the rest follows guacamole_nura's GPL-3.0 (see `LICENSE`).
