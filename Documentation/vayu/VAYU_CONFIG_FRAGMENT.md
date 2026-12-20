# Vayu ACK 5.10 configuration fragment

## Purpose

`arch/arm64/configs/vayu.fragment` is an additive configuration fragment for
the experimental SM8150 / Poco X3 Pro (vayu) port. It is not a standalone
defconfig and must be merged with the intended Android/GKI base configuration.

The fragment only enables symbols already present in this tree and needed for
the staged vayu platform path:

- SPMI PMIC arbiter and Qualcomm Command DB.
- RPMh / RPMh power domains and Qualcomm SPMI/RPMh regulators.
- Qualcomm SPMI PMIC temperature alarm.
- Qualcomm UFS platform glue built-in, since UFS is the device's boot storage.
- QTI PMIC5 BCL and battery state-of-charge thermal sensor.

## Apply and validate

From the kernel source root:

```sh
scripts/kconfig/merge_config.sh -m -O out \
  arch/arm64/configs/gki_defconfig \
  arch/arm64/configs/vayu.fragment

make O=out ARCH=arm64 olddefconfig
```

Then inspect the resolved configuration, not just the fragment:

```sh
grep -E 'CONFIG_(SPMI|SPMI_MSM_PMIC_ARB|QCOM_COMMAND_DB|QCOM_RPMH|QCOM_RPMHPD|REGULATOR_QCOM_(SPMI|RPMH)|QCOM_SPMI_TEMP_ALARM|SCSI_UFS(HCD|HCD_PLATFORM|_QCOM|_CRYPTO)|QTI_BCL_PMIC5|QTI_BCL_SOC_DRIVER)=' out/.config
```

A symbol may be dropped or changed by Kconfig dependencies. Treat the resolved
`out/.config` as authoritative. Run a full kernel build and DTB build before
using the result on a device.

## Deliberately deferred

- `CONFIG_QCOM_KGSL`: the A640 KGSL tree is staged and wired, but its audit
  records that no build, link, firmware probe, or device runtime test has been
  completed. Do not enable it until the first 5.10 build succeeds and the
  A640/GMU/IOMMU/firmware dependencies are verified.
- `CONFIG_MSM_BCL_PERIPHERAL_CTL`: optional peripheral control remains off
  pending dependency review.
- Xiaomi BQ25970, LN8000, QC3.0 charge-pump, USB-PD, OneWire and DS28E16
  drivers: DTS nodes exist, but a matching, validated 5.10 driver path has not
  been established for all of them. A DTS compatible alone does not provide a
  working driver.
- 6000 mAh battery support: do not alter the 5160 mAh gauge profiles by
  changing only a capacity constant. A valid profile needs measured/verified
  cell data (FCC, resistance tables, thermistor and battery identification).

## Audit provenance

- Target: `Lvyana-ren/Kernel-5.10-SM8150_vayu`, branch
  `5.10-vayu-xiaomi-port`.
- Hardware donor/reference: `Lvyana-ren/Xen-Kernel`, branch `Xen`.
- KGSL code baseline: Linux 5.10.226 OnePlus SM8450 KGSL import, with Xen used
  only as the vayu hardware/tuning reference.

This is a staged configuration aid, not a claim that the kernel is boot-ready.
