# Xen Zerion vayu — Stage 2 driver staging status

Date: 2026-12-10  
Target: ACK Linux 5.10.272  
Synchronized branch: `zerion-stage1-synced`  
Hardware donor/reference: `Lvyana-ren/Xen-Kernel`, branch `Xen`

## Current target-tree state

The latest target branch already contains the Xiaomi downstream charger IC driver files and their basic build wiring:

- `drivers/power/supply/ti/ln8000_charger.c`
- `drivers/power/supply/ti/ln8000_charger.h`
- `drivers/power/supply/ti/bq2597x_charger.c`
- `drivers/power/supply/ti/bq25970_reg.h`
- `drivers/power/supply/ti/Kconfig`
- `drivers/power/supply/ti/Makefile`
- `source "drivers/power/supply/ti/Kconfig"` in power-supply Kconfig
- `obj-y += ti/` in power-supply Makefile

Therefore these files were preserved from the current target branch during synchronization; they were not blindly overwritten with older staging copies. The LN8000 and BQ2597x Kconfig options remain opt-in and are not enabled by the default fragment.

## Deliberate safety choices

- Both driver Kconfig options are tristate and have no default; they remain disabled unless explicitly selected.
- The donor's QC30, PD policy manager, USB-PD provider and QPNP PD PHY are not included in this driver-only test.
- No charger policy APIs are stubbed.
- No 6000 mAh battery profile is fabricated.
- The upstream BQ25980 driver is retained; BQ2597x is a distinct downstream implementation.

## Required validation

The GitHub Actions workflow `.github/workflows/zerion-vayu-build.yml` now checks:

1. Generic ARM64 defconfig plus the vayu Zerion fragment.
2. Resolved Kconfig dependency values after `olddefconfig`.
3. LN8000 and BQ2597x module selection.
4. ARM64 `Image.gz` and DTB compilation.
5. Compilation of `drivers/power/supply/ti/`.
6. Upload of configuration, build logs, image, DTBs/DTBOs and driver objects as artifacts.

A successful CI compile is still not proof of device functionality. Before enabling either driver in a device build, verify the vayu DTS compatible strings, I2C bus/address, IRQ GPIO polarity, optional GPIO handling, regulator supplies and charge-pump master/slave topology. Inspect compiler diagnostics and modpost output for unresolved vendor-only API assumptions.

## Not yet validated

- No successful CI build has been observed yet.
- No DTB/DTBO runtime compatibility test has been performed.
- No device boot or charging hardware test has been performed.
- QC30/PPS policy remains a separate future port requiring the donor USB-PD provider API and Xiaomi policy dependencies.
