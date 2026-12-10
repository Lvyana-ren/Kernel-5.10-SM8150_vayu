# Xen Zerion vayu — Stage 2 driver staging status

Date: 2026-12-10
Target: ACK Linux 5.10.272
Branch: `zerion-stage1-config`
Donor: `Lvyana-ren/Xen-Kernel`, branch `Xen`

## Changes staged

The following Xen downstream charger IC sources have been copied into the target tree, preserving their source license headers:

- `drivers/power/supply/ti/ln8000_charger.c`
- `drivers/power/supply/ti/ln8000_charger.h`
- `drivers/power/supply/ti/bq2597x_charger.c`
- `drivers/power/supply/ti/bq25970_reg.h`

Build integration added:

- `drivers/power/supply/ti/Kconfig`
- `drivers/power/supply/ti/Makefile`
- `source "drivers/power/supply/ti/Kconfig"` in the power-supply Kconfig
- `obj-y += ti/` in the power-supply Makefile

The LN8000 driver's unused include of `cp_qc30.h` was removed after checking that the LN8000 source has no references to QC30 symbols. This keeps the IC driver layer independent of the not-yet-ported QC30 policy implementation.

## Deliberate safety choices

- Both driver Kconfig options are tristate and have no default; they remain disabled unless explicitly selected.
- The donor's QC30, PD policy manager, USB-PD provider and QPNP PD PHY were not copied or enabled.
- No charger policy APIs were stubbed.
- No 6000 mAh battery profile was fabricated.
- The existing upstream BQ25980 driver was not replaced; BQ2597x is a distinct downstream driver/IC family implementation.

## Required validation before enabling

This is source staging, not a compile-tested port. Run on the target branch:

```sh
make ARCH=arm64 O=out vayu_defconfig
make ARCH=arm64 O=out olddefconfig
grep -E 'CONFIG_(CHARGER_LN8000|BQ2597X_CHARGE_PUMP)=' out/.config
make ARCH=arm64 O=out -j$(nproc) drivers/power/supply/ti/
```

Then inspect compiler diagnostics and modpost output. Build both options as modules first, with the appropriate target I2C/regmap/power-supply dependencies enabled.

Before runtime enablement, verify the vayu DTS compatible strings, I2C bus/address, IRQ GPIO polarity, optional GPIO handling, regulator supplies, and the charge-pump master/slave topology. The source drivers must also be checked for any vendor-only API assumptions revealed by the 5.10 build.

## Known follow-up

The donor Kconfig historically groups PD/QC objects with the charger options. The target integration intentionally builds only the IC drivers. QC30/PPS remains a separate future port requiring the donor USB-PD provider API and Xiaomi policy dependencies.
