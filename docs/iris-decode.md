# Iris VPU hardware video decode on the OnePlus 7 Pro (SM8150)

Kernel side: patch `0056-media-iris-add-SM8150-Iris1-VPU1-support.patch` + the
`video-codec@aa00000` node in the DTS. Userspace: [`CFM880/iris-vaapi`](https://github.com/CFM880/iris-vaapi).

Result: `vainfo` reports `vpu-vaapi 0.2.0 (qcom-iris)` with H.264 (Constrained
Baseline/Main/High), HEVC (Main/Main10), VP9 (Profile 0/Profile 2) and VP8 VLD.
FFmpeg `-hwaccel vaapi` and Chromium (`VaapiVideoDecoder`) both decode on the VPU.

## 1. Kernel + DTS

Already covered by this repo's `kernel/` patches (`0052`-`0056`) and
`dts/base_guacamole_working.dts`. The DTS node is:

```dts
video-codec@aa00000 {
        compatible = "qcom,sm8150-iris";
        reg = <0x00 0xaa00000 0x00 0x100000>;
        interrupts = <0x00 0xae 0x04>;
        power-domains = <0x600 0x00 0x600 0x01 0x600 0x02 0x6f 0x07>;
        power-domain-names = "venus", "vcodec0", "vcodec1", "cx";
        operating-points-v2 = <0x604>;
        clocks = <...>;
        clock-names = "core", "iface", "bus", "vcodec0_core", "vcodec0_bus", "vcodec1_core", "vcodec1_bus";
        resets = <...>;
        reset-names = "bus", "core", "vcodec0_bus", "vcodec1_bus";
        interconnects = <...>;
        interconnect-names = "video-mem", "cpu-cfg";
        iommus = <0x2b 0x2300 0x60>;
        memory-region = <0x601>;
        firmware-name = "qcom/sm8150/oneplus7/venus.mbn";
        status = "okay";
        ...
};
```

`CONFIG_VIDEO_QCOM_IRIS=m` is already present in the kernel config.
Kernel version stays `6.17.0-sm8150`; only `qcom-iris.ko` differs from r34.

## 2. Firmware — **must come from the phone's own `modem_b`**

The Xiaomi Pad 5 `venus.mbn` from `nabu-iris` is rejected by this device's
TrustZone with `qcom_scm_pas_init_image` → `-22 (EINVAL)`. Use the Venus firmware
already on the phone, inside the `modem_b` partition:

```sh
mkdir -p /mnt/modem_b
mount -o ro /dev/disk/by-partlabel/modem_b /mnt/modem_b
ls -la /mnt/modem_b/image/venus.*
#   venus.mdt  7020
#   venus.b00  212
#   venus.b01  6808
#   venus.b02  1057220
#   venus.b03  40516
#   venus.b04  32

cd /lib/firmware/qcom/sm8150/oneplus7
cp /mnt/modem_b/image/venus.mdt venus.mbn    # driver looks up venus.mbn
cp /mnt/modem_b/image/venus.mdt .
cp /mnt/modem_b/image/venus.b0[0-4] .
umount /mnt/modem_b
```

## 3. Rootfs configuration

```sh
install -m 0644 rootfs/99-qcom-iris.conf          /etc/modprobe.d/99-qcom-iris.conf
install -m 0644 rootfs/99-qcom-iris-dmaheap.rules /etc/udev/rules.d/99-qcom-iris-dmaheap.rules
udevadm control --reload-rules
```

`99-qcom-iris.conf`:
```
options qcom_iris allow_fw_boot=1 cached_capture=1
```
`99-qcom-iris-dmaheap.rules`:
```
SUBSYSTEM=="dma_heap", KERNEL=="system", MODE="0666"
```
(the `/dev/dma_heap/system` node is created by the kernel; Chrome's GPU process needs it writable — otherwise VA surface allocation falls back to memfd and Chrome falls back to software decode).

## 4. iris-vaapi userspace

Build on the phone (Alpine/Nura, aarch64) — it takes a minute or two:

```sh
apk add gcc make musl-dev libva-dev libdrm-dev linux-headers libva-utils
git clone https://github.com/CFM880/iris-vaapi.git /root/iris-vaapi
cd /root/iris-vaapi
make -j"$(nproc)"
./install-system.sh   # installs vpu_drv_video.so + udev rule + modprobe conf
                      # (then restore allow_fw_boot=1 in /etc/modprobe.d/99-qcom-iris.conf
                      #  or copy rootfs/99-qcom-iris.conf over it as in step 3)
```

`vpu_drv_video.so` lands in the libva driver directory (`/usr/lib/dri/` on Nura).

Make the driver selection persistent for the desktop session, e.g. append to
`/etc/environment`:

```
LIBVA_DRIVER_NAME=vpu
```

## 5. Verify

```sh
lsmod | grep qcom_iris                     # qcom_iris loaded (auto via OF modalias)
ls /sys/class/video4linux/*/name           # qcom-iris-decoder / qcom-iris-encoder
ls -l /dev/dma_heap/system                 # crw-rw-rw-
LIBVA_DRIVER_NAME=vpu VPU_PLATFORM=qcom-iris vainfo
```

Expect `vpu-vaapi 0.2.0 (qcom-iris)` and `VAEntrypointVLD` for H.264 / HEVC
Main+Main10 / VP9 Profile0+Profile2.

FFmpeg:

```sh
LIBVA_DRIVER_NAME=vpu ffmpeg -hwaccel vaapi -vaapi_device /dev/dri/renderD128 \
  -i input.mp4 -an -f null -
```

Chromium:

```sh
LIBVA_DRIVER_NAME=vpu chromium --enable-features=VaapiVideoDecoder
# chrome://gpu → Video Acceleration Information; chrome://media-internals → kVideoDecoderName
```

Note: the Iris VPU has no AV1 support. Sites that prefer AV1 (Bilibili's
default codec order is AV1 → HEVC → AVC) will software-decode unless the site
is told to use AVC/H.264 (Bilibili: player settings → 编码 → AVC; the preference
key is `bilibili_player_codec_prefer_type=2`). `h264ify` forces YouTube to H.264.

## 6. Troubleshooting

- `qcom_scm_pas_init_image` returns `-22`: wrong firmware — use the phone's own
  `modem_b` `venus.*` files (see step 2).
- No `/dev/video*` iris nodes: check `/proc/device-tree/soc@0/video-codec@aa00000`
  exists and `dmesg | grep -i iris`.
- `vainfo` fails / no surfaces: check `/dev/dma_heap/system` permissions and
  `cat /sys/module/qcom_iris/parameters/cached_capture`.
- `qcom_iris` stays loaded with firmware uploaded even if iris-vaapi isn't
  installed yet; the module is in the kernel package (`lib/modules/6.17.0-sm8150/.../qcom-iris.ko`).
