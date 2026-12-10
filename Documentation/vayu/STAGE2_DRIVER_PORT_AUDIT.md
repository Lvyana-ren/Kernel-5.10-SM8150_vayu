# Xen Zerion vayu — Stage 2 driver-port audit

Date: 2026-12-10  
Target: ACK 5.10.272, branch `5.10-vayu-xiaomi-port`  
Staging branch: `zerion-stage1-config`  
Hardware donor: `Lvyana-ren/Xen-Kernel`, branch `Xen`

## Executive result

Stage 1 is configuration-only. The next highest-risk gap is not a missing generic Qualcomm framework: it is the absence of several Xiaomi downstream power-delivery and charging drivers that exist in Xen 4.14.

This audit is source-tree inspection only. No compile, Kconfig resolution, DT validation, or device test has been performed. A source file being present in the donor does not establish API compatibility with ACK 5.10.

## 1. Confirmed donor/target delta: Xiaomi charging and USB-PD

### Target 5.10

The initial staging audit found these paths absent from the earlier target snapshot. During synchronization against the latest `5.10-vayu-xiaomi-port` head, the current target was found to already contain the following charger IC paths (and their basic TI Kconfig/Makefile integration):

- `drivers/power/supply/ti/ln8000_charger.c`
- `drivers/power/supply/ti/ln8000_charger.h`
- `drivers/power/supply/ti/bq2597x_charger.c`
- `drivers/power/supply/ti/bq25970_reg.h`
- `drivers/power/supply/ti/cp_qc30.c`
- `drivers/power/supply/ti/cp_qc30.h`
- `drivers/power/supply/ti/pd_policy_manager.c`
- `drivers/power/supply/ti/pd_policy_manager.h`
- `include/linux/usb/usbpd.h`
- `drivers/usb/pd/policy_engine.c`
- `drivers/usb/pd/qpnp-pdphy.c`
- `drivers/usb/pd/Makefile` and donor-specific PD Kconfig integration

**Updated finding:** the latest target branch does have `drivers/power/supply/ti/`. The synchronized branch preserves the current target copies rather than replacing them with older staging copies. The presence of source and Kbuild wiring is not proof of 5.10 compile compatibility or correct DTS/hardware behavior; CI build and device validation remain required.

### Xen donor

The Xen branch has the above driver files. The approximate source sizes inspected were:

- LN8000 charger: 56.7 KB
- BQ2597x charger: 58.1 KB
- QC30 charge-pump policy: 32.0 KB
- PD policy manager: 40.7 KB
- downstream USB-PD header: 4.5 KB

The donor's LN8000 source includes `cp_qc30.h`; the BQ2597x driver uses regulator, GPIO, I2C, power-supply and debugfs APIs; QC30 and PD policy depend on `pmic-voter` and vendor USB-PD interfaces. This is a coupled subsystem, not a set of independent files.

## 2. Required port sequence

Do not enable QC3/QC30 or PPS policy before the provider layer exists.

1. **Inventory and isolate the charger IC layer**
   - Port LN8000 and BQ2597x driver/header pairs.
   - Add target Kconfig and Makefile entries only after reviewing target 5.10 power-supply APIs and all referenced helper symbols.
   - Confirm the actual vayu DTS compatibles, I2C addresses, GPIOs, interrupts, regulators and power-supply names against the donor's OF match tables.
   - Keep both options disabled until the drivers compile and DT matches are verified.

2. **Port the USB-PD provider**
   - Port the donor `usbpd.h`, policy engine and QPNP PD PHY only as a coherent unit.
   - Audit all includes, exported symbols, notifier contracts, workqueue lifecycle, locking, power-supply properties, Type-C class interactions and SMB provider functions.
   - Search for all call sites of `smb_get_usbpd`, `usbpd_fetch_pdo`, `usbpd_select_pdo`, PPS status helpers and any vendor-only structures before deciding the minimal provider surface.
   - Do not stub these APIs to make the build pass; they control charging policy and negotiated voltage/current.

3. **Port QC30 policy last**
   - Integrate `cp_qc30` and `pd_policy_manager` only after the provider API is stable.
   - Preserve Xiaomi power-supply ABI expected by userspace.
   - Check thermal and battery-current limits, charge-pump master/slave topology, adapter capability negotiation, and safe fallback to standard charging.
   - Add fault handling for detach, timeout, I2C errors, over-temperature, over-current and failed PDO/PPS negotiation.

4. **Validate with staged build**
   - First compile the charger IC drivers with policy disabled.
   - Then compile PD provider.
   - Finally compile QC30/PPS policy.
   - Build with `W=1` where practical and inspect unresolved symbols/modpost output.
   - Only after that, validate DTB/DTBO and device charging behavior.

## 3. KGSL / Adreno 640

Keep the 5.10 target KGSL implementation as the baseline. The Xen 4.14 KGSL is a hardware-behavior and tuning reference, not a wholesale replacement.

Before enabling `CONFIG_QCOM_KGSL`, validate:

- Kconfig dependencies and resolved .config.
- KGSL platform compatible and resource names against vayu DTS.
- GPU and GMU clocks, power domains, OPP and voltage tables.
- IOMMU context banks/stream IDs and interconnect paths.
- Firmware filenames and availability from the device vendor firmware.
- ioctl/sysfs/debugfs ABI expected by the ROM's vendor graphics stack.
- Runtime suspend/resume, GMU boot, GPU faults and thermal throttling.

A640 firmware references in source do not mean the firmware binaries are present in this kernel repository. Obtain firmware from a legitimate matching vendor image; do not fabricate or substitute unrelated firmware.

## 4. Battery capacity and fuel gauge

The current vayu DTS profiles identified in the earlier audit are NVT and Sunwoda 5160 mAh profiles. Keep those profiles unchanged until the physical cell/pack is identified.

A 6000 mAh profile cannot safely be created by changing a capacity constant. It requires validated cell-specific FCC, resistance-versus-temperature tables, thermistor behavior, battery ID and gauge configuration. Wrong parameters can produce incorrect state-of-charge and thermal/current behavior.

## 5. Security and licensing gate

The Xen donor's DS28E16 implementation reportedly contains hard-coded authentication material. Do not transplant secrets or device-specific keys. First establish whether the target hardware uses this authenticator, whether the code is needed, and whether keys are provisioned per device. Keep any private authentication material out of public commits.

For every imported donor file, preserve SPDX/license headers and author attribution, record the source path and commit, and check license compatibility before committing.

## 6. Next concrete implementation unit

The safest next validation unit is **LN8000 + BQ2597x driver-only compile**, excluding QC30 policy and downstream USB-PD. These files already exist in the latest target branch, so first establish whether they compile cleanly against the synchronized 5.10 tree before changing their implementation.

Before code is copied, compare each donor file against ACK 5.10 APIs and inspect the target's existing power-supply/Kconfig conventions. The port should be committed on a dedicated branch/PR so it can be built and reverted independently.

## References

- Target branch: https://github.com/Lvyana-ren/Kernel-5.10-SM8150_vayu/tree/5.10-vayu-xiaomi-port
- Xen donor: https://github.com/Lvyana-ren/Xen-Kernel/tree/Xen
- Xen LN8000: https://github.com/Lvyana-ren/Xen-Kernel/blob/Xen/drivers/power/supply/ti/ln8000_charger.c
- Xen BQ2597x: https://github.com/Lvyana-ren/Xen-Kernel/blob/Xen/drivers/power/supply/ti/bq2597x_charger.c
- Xen QC30: https://github.com/Lvyana-ren/Xen-Kernel/blob/Xen/drivers/power/supply/ti/cp_qc30.c
- Xen PD policy: https://github.com/Lvyana-ren/Xen-Kernel/blob/Xen/drivers/power/supply/ti/pd_policy_manager.c

