# KGSL / Adreno 640 port audit

## Source selection

- Target kernel: ACK Linux 5.10.272, branch `5.10-vayu-xiaomi-port`.
- Primary KGSL baseline: `OnePlusOSS/android_kernel_oneplus_sm8450`, branch `oneplus/sm8450_v_15.0.0_oneplus_10_pro`, Linux 5.10.226.
- Vayu hardware/tuning reference: `Lvyana-ren/Xen-Kernel`, branch `Xen`, Linux 4.14.357.

The OnePlus source is used as the primary code baseline because it is already Linux 5.10 and contains Adreno A640 support. Xen remains the reference for vayu-specific behavior and tuning. This avoids transplanting the entire 4.14 KGSL stack into ACK 5.10.

## Imported and wired

- Full 132-file `drivers/gpu/msm/` KGSL tree.
- KGSL Kconfig/Kbuild integration through `drivers/gpu/Kconfig`, `drivers/gpu/Makefile` and `drivers/Kconfig`.
- Qualcomm IOMMU helper and QCOM io-pgtable implementation:
  - `drivers/iommu/qcom-iommu-util.c`
  - `drivers/iommu/qcom-io-pgtable-arm.c`
  - `drivers/iommu/arm/arm-smmu/` QCOM-enabled 5.10 implementation, including QCOM PM/debug support.
- QCOM IOMMU Kconfig/Kbuild integration.
- KGSL-specific SCM aperture functions for protected SMMU aperture setup.
- Qualcomm headers for KGSL, secure buffer, IOMMU, io-pgtable and clock interfaces.
- SM8150 GPU/GMU device-tree compatible strings now expose the KGSL match IDs while retaining the existing Adreno/DRM compatibles.

The imported A640 GPU table entry specifies:
- GPU revision A640, core 6, revision 4.0.
- 1 MiB GMEM.
- GMU firmware `a640_gmu.bin`.
- ZAP firmware `a640_zap`.
- SQE firmware `a630_sqe.fw`.

## Compatibility edits

- Removed OPLUS-only reserve-area include and OPLUS-only Kbuild include path.
- Removed OPLUS-only Kconfig options from the imported KGSL Kconfig.
- Secure dma-buf imports fail closed with `-EOPNOTSUPP` because target ACK does not yet provide the Qualcomm mem-buf VMID ownership validation API. This avoids bypassing CP_PIXEL security checks.
- L3 DCVS voting is disabled because the target does not yet provide the vendor DCVS service.
- Implemented QCOM GPU branch retention flag writes for SM8150 GPUCC `clk_branch2_ops` (CBCR bits for peripheral and memory retention). The QCOM clock dump helper remains a no-op debug hook.

## Remaining work before enabling KGSL

1. Validate the QCOM GPU branch retention flag implementation on SM8150 hardware and port the optional clock dump/debug helper if needed.
2. Port a compatible mem-buf VMID ownership API if secure external dma-buf import is required.
3. Confirm the vayu GPU/GMU OPP, clock, power-domain, IOMMU stream-ID and interconnect configuration against the target ROM's device tree.
4. Stage the exact A640 GMU/ZAP/SQE firmware from a permitted device firmware source; binaries are not included in this kernel source port.
5. Build and fix compile/link errors. No build has been run yet.
6. Enable `CONFIG_QCOM_KGSL` only after a successful module build, then test GPU probe, GMU boot, IOMMU mapping, userspace KGSL ABI, DVFS, suspend/resume and graphics workloads.

## Validation status

- Linux 5.10 KGSL source baseline imported: yes (132 files).
- A640 support identified: yes.
- QCOM ARM SMMU / io-pgtable support staged: yes.
- KGSL SCM aperture helpers staged: yes.
- Kconfig/Kbuild wiring: yes.
- QCOM GPU branch retention flags: implementation staged; hardware validation pending.
- Secure dma-buf VMID validation: unavailable; secure imports fail closed.
- Kernel build: not run.
- DTB/DTBO build: not run.
- Device boot / GPU runtime test: not run.

This is an experimental staged port, not a boot-ready kernel or a validated Adreno 640 implementation.
