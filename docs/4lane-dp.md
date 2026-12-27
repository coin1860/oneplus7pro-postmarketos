# 4-lane USB-C DisplayPort on the OnePlus 7 Pro (guacamole)

Kernel: patches `0052`-`0055` (backport of the Linux 6.18 `qmp-combo` Type-C
mux / QMPPHY_MODE series) + DTS changes:

- `displayport-controller@ae90000` port@1 endpoint:
  `data-lanes = <0x00 0x01 0x02 0x03>;`
  `link-frequencies = /bits/ 64 <1620000000 2700000000 5400000000 8100000000>;`
  (HBR3 = 8.1 Gbps is the top rate; mm DP OPP table has 540 MHz HBR2 and 810 MHz HBR3)
- `phy@88e8000`: add `mode-switch;` (keeps `orientation-switch;`) so the
  typec mux finds QMP combo and can switch to `QMPPHY_MODE_DP_ONLY`
- (from earlier work) battery `constant-charge-voltage-max-microvolt = <4000000>`

## Hardware

- Adapter used for verification: **Xiaomi 1st-gen USB-C → Mini DP** (ZJQ02TM;
  it has two USB-A ports, unpowered/broken on this unit) — with the boot patch
  it negotiates 4 lanes and drives **3840x2160@60** and **3440x1440@144**.
- Pin assignment matters more than the connector shape: the partner has to
  advertise a 4-lane DP assignment (`[E]` in `pin_assignment`). Some multi-port
  docks/hubs pick 2 lanes (pin assignment D) and stay at 1080p/1440p.
- For 3440x1440@144 use a DP 1.4 / HBR3 rated cable and adapter (HBR3 = 8.1 Gbps).
  With HBR2 4-lane (540 MHz) the practical cap is ~4K60 or ~3440x1440@120 (8-bit).
- Monitor example used for testing: Xiaomi 34" ultrawide XMMNTWQ34
  (3440x1440@144, DP1.4, no DSC).

## Check what the link negotiated

```sh
# pin assignment of the connected partner: [E] means 4-lane DP-only
cat $(find /sys/class/typec -name pin_assignment | head -1)

# link state: num_lanes = 4, rate = 540000 (HBR2) or 810000 (HBR3), bpp 24/30
cat /sys/kernel/debug/dri/0/DP-1/dp_debug | head -30

# advertised modes (should list 3440x1440 / 3840x2160 etc.)
cat /sys/class/drm/card0-DP-1/modes
```

Expected with the 4-lane patch: `num_lanes = 4`, `rate = 540000` (HBR2) or
`810000` (HBR3). With HBR3 the 3440x1440@144 mode is available; 4K60 works at
either rate.

## KDE Plasma / kscreen-doctor

```sh
export XDG_RUNTIME_DIR=/run/user/10000 WAYLAND_DISPLAY=wayland-1
kscreen-doctor -o

# 3440x1440 @ 144 (HBR3) or @ 120 (HBR2)
kscreen-doctor output.DP-1.mode.3440x1440@144 output.DP-1.scale.1 output.DP-1.enabled
kscreen-doctor output.DP-1.mode.3440x1440@120 output.DP-1.scale.1 output.DP-1.enabled

kscreen-doctor output.DP-1.position.0,0
```

## Gotchas

- **Do not disable the internal DSI output** (`output.DSI-1.disable`) while DP
  is in use on this kernel/KWin: the external monitor can go blue/no-picture
  even though `dp_debug` is fine and screenshots look right. Keep `DSI-1`
  enabled and dim it instead:

  ```sh
  kscreen-doctor output.DSI-1.brightness.0   # backlight goes to 1/1023
  ```

  A black wallpaper on the DSI containment makes the AMOLED essentially dark.
  A systemd user service can do this on DP hotplug and restore brightness when
  the cable is unplugged.
- `qcom-qmp-combo-phy: phy initialization timed-out` +
  `gcc_usb3_prim_phy_pipe_clk already disabled` WARN at cable insertion is the
  known upstream `qmp-combo` orientation/mode-change issue; the 4-lane series
  helps, but HPD/mode changes can still log it.
- If the monitor/EDID is not detected, force an HPD re-probe:
  `ALT=$(dirname "$(dirname "$(find /sys/class/typec -name pin_assignment | head -1)")"); echo 0 > "$ALT/active"; sleep 1; echo 1 > "$ALT/active"` (or replug).
- DP audio is unavailable (no HDMI/DP AFE port on ADSP); use the phone speaker.
- Rollback: keep a known-good `boot.img` from your work and
  `fastboot flash boot_b <old-boot.img>` (only ever flash `boot_b`).
