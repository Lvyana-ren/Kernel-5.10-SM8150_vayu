# Xen Zerion vayu — Stage 1 integration

Target branch: `5.10-vayu-xiaomi-port`  
Staging branch: `zerion-stage1-config`  
Base: ACK Linux 5.10.272  
Hardware reference: Xen-Kernel branch `Xen` (vayu / SM8150)

## Scope

This change stages a device configuration fragment only. It does not replace the generic ACK `defconfig`, does not copy the 4.14 Xen defconfig wholesale, and does not claim that the kernel is boot-ready.

The target generic defconfig already has the following SM8150 foundations enabled:

- `CONFIG_ARCH_QCOM=y`
- `CONFIG_ARM_QCOM_CPUFREQ_HW=y`
- `CONFIG_SPMI=y`
- `CONFIG_QCOM_RPMH=y`
- `CONFIG_QCOM_RPMHPD=y`
- `CONFIG_QCOM_QFPROM=y`
- `CONFIG_SM_GCC_8150=y`
- `CONFIG_SM_GPUCC_8150=y`
- `CONFIG_SCSI_UFSHCD=y`
- `CONFIG_SCSI_UFSHCD_PLATFORM=y`
- `CONFIG_REGULATOR_QCOM_RPMH=y`
- `CONFIG_REGULATOR_QCOM_SPMI=y`

The actual gaps found in the generic defconfig are that Qualcomm SPMI PMIC Arbiter is not explicitly enabled, Qualcomm Command DB is not enabled, and Qualcomm UFS support is modular (`m`) rather than built-in. The Xen vayu defconfig uses SPMI PMIC Arbiter, Command DB, built-in UFS Qualcomm support, and the PMIC5/SOC BCL sensors.

## Fragment

Use `arch/arm64/configs/vayu_zerion_stage1.fragment` as a merge fragment. From the kernel root:

```sh
ARCH=arm64 scripts/kconfig/merge_config.sh \
  arch/arm64/configs/defconfig \
  arch/arm64/configs/vayu_zerion_stage1.fragment

make ARCH=arm64 olddefconfig
```

Then inspect the resolved values, not just the fragment:

```sh
grep -E 'CONFIG_(SPMI|SPMI_MSM_PMIC_ARB|OF_RESERVED_MEM|QCOM_COMMAND_DB|QCOM_RPMH|QCOM_RPMHPD|QTI_BCL|SCSI_UFS|REGULATOR_QCOM)' .config
```

Important Kconfig dependencies:

- `SPMI_MSM_PMIC_ARB` is inside the `SPMI` menu and requires `ARCH_QCOM` (or `COMPILE_TEST`) and `HAS_IOMEM`.
- `QCOM_COMMAND_DB` requires `ARCH_QCOM` (or `COMPILE_TEST`) and `OF_RESERVED_MEM`.
- `QCOM_RPMHPD` requires both `QCOM_RPMH` and `QCOM_COMMAND_DB`.
- `QTI_BCL_PMIC5` requires `SPMI` and `THERMAL_OF`; `QTI_BCL_SOC_DRIVER` requires `THERMAL_OF`.
- `SCSI_UFS_QCOM` must resolve with `SCSI_UFSHCD_PLATFORM` and `ARCH_QCOM`.

If any requested symbol resolves to `n`, inspect its dependency chain in the target branch before adding more symbols. Do not force a symbol through Kconfig `select` hacks.

## KGSL / Adreno 640 gate

KGSL is intentionally not enabled by this fragment.

The target already contains the staged 5.10 KGSL port documented in:

- `Documentation/vayu/KGSL_A640_PORT_AUDIT.md`
- `Documentation/vayu/KGSL_A640_PORT_STATUS.md`

Those notes explicitly record that the source was imported and wired but no kernel build, DTB/DTBO build, device boot, or GPU runtime test has been completed. Enable `CONFIG_QCOM_KGSL` only after the first build and dependency audit pass. The target Kconfig requires `ARCH_QCOM`, `IOMMU_SUPPORT`, and `QCOM_QFPROM`; the runtime gate additionally includes the SM8150 GPU/GMU clocks, OPPs, power domains, IOMMU stream IDs, interconnect, firmware, and vendor KGSL userspace ABI.

Do not import the Xen 4.14 KGSL wholesale over the existing 5.10 KGSL tree. Xen is the vayu hardware/tuning reference; the 5.10 OnePlus SM8450-derived tree remains the code baseline for KGSL.

## Findings deliberately not changed yet

1. `SM_VIDEOCC_8150` and `SM_VIDEOCC_8250` selected nonexistent `SDM_GCC_8150` / `SDM_GCC_8250` symbols. The staging branch corrects these to the defined `SM_GCC_8150` / `SM_GCC_8250` symbols. Confirm with `olddefconfig` and a full build.
2. The target already contains Xiaomi downstream LN8000 and BQ2597x charger sources, headers, TI subdirectory Kconfig entries, and Makefile wiring. Their symbols (`CHARGER_LN8000`, `BQ2597X_CHARGE_PUMP`) remain disabled pending build/runtime validation. The LN8000 driver matches `lionsemi,ln8000`; BQ2597x matches `ti,bq2597x-standalone/master/slave`.
3. Xen branch `Xen` additionally contains `cp_qc30.c/.h`, `pd_policy_manager.c/.h`, and a downstream USB-PD stack (`drivers/usb/pd/policy_engine.c`, `qpnp-pdphy.c`, `usbpd.h`). The target has `include/linux/pmic-voter.h` and the `QCOM_PMIC_VOTER` framework, but lacks the vendor `include/linux/usb/usbpd.h` API and the corresponding downstream USB-PD provider. The policy manager also calls `smb_get_usbpd`, `usbpd_fetch_pdo`, `usbpd_select_pdo`, and PPS status helpers. The Xen policy engine is a substantial downstream subsystem (~146 KB) with vayu-specific conditionals, so it needs a separate 5.10 API/dependency port and review of its SMB/PD PHY provider; it is not a safe file-only port. Keep QC3/QC30 policy out of the build until that provider and Xiaomi power-supply ABI are implemented. DS28E16 also contains hard-coded authentication material in the donor; do not copy that material blindly.
4. The vayu DTS currently includes 5160 mAh NVT and Sunwoda battery profiles. Do not relabel these as 6000 mAh. A correct 6000 mAh profile needs cell-specific FCC, resistance, temperature and identification data.
5. DTS nodes for Xiaomi USBPD, OneWire and DS28E16 do not prove that matching drivers are present or functional. Audit each compatible against driver match tables, Kconfig and Kbuild before enabling.
6. No validated fuel-gauge, touchscreen, fingerprint, NFC or audio integration is claimed by this stage.

## Validation state

- Repository files staged on an isolated branch: yes.
- Kconfig fragment merged with `olddefconfig`: not run (requires a kernel build environment).
- Kernel build: not run.
- DTB/DTBO build: not run.
- Device boot / hardware test: not run.

This branch is a conservative configuration staging point, not a tested kernel release.
