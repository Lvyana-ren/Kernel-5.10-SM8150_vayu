# KGSL Adreno 640 staged port status

Target: ACK Linux 5.10.272, branch `5.10-vayu-xiaomi-port`  
Primary KGSL baseline: OnePlus SM8450 Linux 5.10.226  
Hardware/tuning reference: Xen-Kernel branch `Xen` (Linux 4.14.357)

## Imported source

- Complete 132-file `drivers/gpu/msm/` KGSL tree from the Linux 5.10.226 OnePlus SM8450 kernel.
- Adreno A640 core definition, A6xx GMU, HFI, ringbuffer, preemption, snapshot and power-management code.
- Qualcomm ARM SMMU extensions and QCOM io-pgtable helpers from the same Linux 5.10.226 baseline.
- KGSL-specific SCM SMMU aperture helper APIs.
- Kconfig/Kbuild integration for KGSL and QCOM IOMMU support.
- SM8150 GPU/GMU DT compatible strings updated to expose KGSL's expected match IDs while retaining existing Adreno/DRM compatibles.

## Xen A640 tuning cross-check

Compared the Xen 4.14 A640 implementation against the imported 5.10.226 A640 baseline:
- GBIF QSB Side0-3 values and QoS register value match.
- The only HWCG register difference identified in the A640 table was `A6XX_RBBM_CLOCK_HYST_TEX_FCHE`; Xen uses `0x00000777`, which has been applied to the 5.10 A640 table.
- 4.14 feature flags were not copied across because the 5.10 driver has a different core descriptor/feature model.

## A640 firmware contract

The imported A640 table expects:
- `a640_gmu.bin`
- `a640_zap`
- `a630_sqe.fw`

Firmware binaries have not been added to the repository.

## Compatibility work already applied

- Removed OPLUS-only KGSL includes, Kbuild paths and Kconfig options.
- Secure dma-buf imports fail closed with `-EOPNOTSUPP` because the target does not yet have Qualcomm mem-buf VMID ownership validation.
- Optional L3 DCVS voting disabled until a compatible DCVS implementation is available.
- Implemented QCOM GPU branch retention flag writes for SM8150 GPUCC `clk_branch2_ops`; hardware behavior still needs validation. The clock dump helper remains a no-op debug hook.

## Remaining blockers

1. Validate QCOM GPU branch retention flags on device; optionally port the QCOM clock dump/debug helper.
2. Add compatible secure mem-buf VMID ownership validation if protected dma-buf imports are required.
3. Verify vayu-specific GPU/GMU clocks, OPPs, power domains, IOMMU stream IDs, interconnect and firmware packaging.
4. Run the first ACK 5.10 build and resolve compile/link issues.
5. Enable `CONFIG_QCOM_KGSL` in the device config only after successful build validation.
6. Perform device tests: GPU probe, GMU firmware boot, SMMU mappings, KGSL userspace ABI, DVFS, suspend/resume and graphics workloads.

## Validation gates

- KGSL 5.10 source imported and wired: yes.
- A640 table entry present: yes.
- QCOM ARM SMMU and SCM aperture support staged: yes.
- Kernel build: **not run**.
- DTB/DTBO build: **not run**.
- Device boot and GPU runtime tests: **not run**.

Do not treat this branch as a boot-ready kernel release.
