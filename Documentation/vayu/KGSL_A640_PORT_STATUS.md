# KGSL Adreno 640 staged port status

## Source baseline

- Target: ACK Linux 5.10.272, branch `5.10-vayu-xiaomi-port`.
- KGSL baseline: `OnePlusOSS/android_kernel_oneplus_sm8450`, branch `oneplus/sm8450_v_15.0.0_oneplus_10_pro`, Linux 5.10.226.
- Hardware reference/tuning donor: `Lvyana-ren/Xen-Kernel`, branch `Xen`, Linux 4.14.357.
- The 5.10.226 source is used as the compatibility baseline; Xen is used as the Vayu-specific reference, not as the primary code transplant.

## Imported

- Full 132-file `drivers/gpu/msm/` KGSL source tree.
- KGSL Kconfig and Kbuild integration through `drivers/gpu/Kconfig`, `drivers/gpu/Makefile`, and `drivers/Kconfig`.
- Qualcomm KGSL headers: `include/linux/msm_kgsl.h`, `include/soc/qcom/secure_buffer.h`, QCOM IOMMU/io-pgtable interfaces, QCOM clock interface and regulator-level bindings.
- Adreno A640 entry confirmed in the imported `adreno-gpulist.h`: core 6, revision 4.0, 1 MiB GMEM, `a640_gmu.bin`, `a640_zap`, `a630_sqe.fw`.

## Initial compatibility changes

- Removed OPLUS-only include path from KGSL Kbuild.
- Removed unconditional OPLUS reserve-area header include from KGSL core; OPLUS-only code remains behind its feature guards.
- Disabled secure dma-buf import when mem-buf VMID ownership metadata is unavailable. Secure imports fail closed rather than bypassing CP_PIXEL validation.
- Disabled L3 DCVS vote path because target ACK 5.10 does not yet provide the vendor DCVS API.
- Added no-op stubs for QCOM clock retention flags to keep call sites linkable; this does **not** reproduce the hardware retention behavior.

## Critical blockers before build/enable

1. KGSL's QCOM IOMMU helper functions and custom io-pgtable allocation still need their implementation and integration with target ARM SMMU.
2. KGSL-specific SCM aperture APIs (`qcom_scm_kgsl_set_smmu_aperture*`) are not present in target SCM implementation.
3. QCOM clock branch retention flags are currently no-op and must be implemented for correct power behavior.
4. Secure dma-buf VMID validation is disabled; protected external buffer import is unavailable until a compatible mem-buf implementation is integrated.
5. Vayu-specific KGSL DT resources, IOMMU context configuration, OPP tables, bus paths and firmware packaging still need comparison against the existing vayu DTS.
6. No compile or runtime tests have been run.

## Safety gates

- `CONFIG_QCOM_KGSL` is not enabled in defconfig.
- Do not ship or flash this staged branch as a working GPU kernel.
- Next step is to port the QCOM IOMMU + SCM dependencies, then run a module build and resolve compiler/linker errors before enabling KGSL.
