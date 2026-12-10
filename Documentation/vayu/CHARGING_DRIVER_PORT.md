# Xiaomi vayu charge-pump driver port

## Donor and provenance

The following source files are staged from
`Jebaitedneko/android_kernel_xiaomi_vayu`, branch `caf` (Linux 4.14.190):

- `drivers/power/supply/ti/ln8000_charger.c`
- `drivers/power/supply/ti/ln8000_charger.h`
- `drivers/power/supply/ti/bq2597x_charger.c`
- `drivers/power/supply/ti/bq25970_reg.h`

The donor is a Poco X3 Pro / vayu-specific kernel and its DTS compatible
strings match the target vayu overlay:

- `lionsemi,ln8000`
- `ti,bq2597x-standalone`

The source retains its original copyright and GPL notices. The register header
files carry an SPDX GPL-2.0 identifier. No proprietary firmware or userspace
component was copied.

## 5.10 integration changes

- Added a dedicated `drivers/power/supply/ti/Kconfig` and `Makefile`.
- Sourced the TI Kconfig from the power-supply Kconfig and added the TI
  subdirectory to Kbuild.
- Removed the unused `cp_qc30.h` include from the LN8000 IC driver. The
  LN8000 source did not reference declarations from that header, so this
  separates the physical charger IC driver from the higher-level charge
  policy stack.
- Enabled the BQ2597x OF modalias table so the matching I2C driver can be
  autoloaded when built as a module.

Both config options are intentionally disabled by default. Do not enable them
until a Linux 5.10 build succeeds and probe/runtime behavior is verified.

## PMIC voter framework

The PMIC voter API and implementation are also staged from the Linux 5.10.226
OnePlus SM8450 source:

- `include/linux/pmic-voter.h`
- `drivers/power/supply/qcom/pmic-voter.c`

The framework has a dedicated `CONFIG_QCOM_PMIC_VOTER` option and is disabled
by default. It is not yet added to the vayu config fragment because no Xiaomi
charge-policy consumer is enabled yet. The framework should be built and API-
checked before enabling the higher-level policy stack.

## Not included in this stage

The charge-policy layer is separate from the physical IC drivers:

- `cp_qc30.c`
- `pd_policy_manager.c`
- Xiaomi `xiaomi,cp-qc30` and `xiaomi,usbpd-pm` platform drivers

The donor policy code depends on Qualcomm PMIC voter services, including
`find_votable()`, `vote()`, and `get_effective_result()`. The framework is now
staged from a 5.10 donor, but the policy layer still needs custom power-supply
property and ABI compatibility work before it can be wired.
Do not create stub voter functions: that could produce unsafe charge-current
or voltage control.

## Validation still required

1. Run `olddefconfig` and verify the new symbols are present and disabled by
   default.
2. Build both objects with `CONFIG_CHARGER_LN8000=m` and
   `CONFIG_BQ2597X_CHARGE_PUMP=m`.
3. Fix any 4.14-to-5.10 API/compiler issues without changing charger safety
   thresholds.
4. Verify I2C bus/address, IRQ polarity, GPIO/pinctrl and supply names against
   the target ROM DTB.
5. Test device detection, ADC values, charge enable/disable, fault handling,
   suspend/resume and unplug/replug on hardware.

A source file being present and Kbuild-wired is not evidence that fast charging
is functional or safe.
