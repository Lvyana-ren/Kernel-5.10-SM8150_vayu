# KGSL / Adreno 640 Port Audit

## Scope

- Target: `Kernel-5.10-SM8150_vayu`, branch `5.10-vayu-xiaomi-port` (ACK Linux 5.10.272).
- Donor: `Xen-Kernel`, branch `Xen` (Linux 4.14.357).
- GPU: Qualcomm Adreno 640 (A6xx), Snapdragon 855+ / SM8150 family.
- This audit deliberately uses the Xen branch, not Xen-KSU.

## Donor inventory

The donor contains 92 files under `drivers/gpu/msm/`:
- KGSL core: device registration, ioctl, memory/shared-memory, MMU/IOMMU, power control, devfreq/power scaling, events, sync/fences, debugfs and snapshots.
- Adreno layer: generic Adreno code, A3xx/A4xx/A5xx/A6xx generation backends, ringbuffer, dispatch, preemption, performance counters, trace and compatibility.
- A6xx GMU/HFI: GMU core, GMU transport, HFI, A6xx GMU and RGMU paths.

The donor's `adreno-gpulist.h` explicitly contains an Adreno A640 entry:
- GPU revision: `ADRENO_REV_A640`
- Core/revision tuple: 6 / 4.0
- GMU firmware name: `a640_gmu.bin`
- ZAP firmware name: `a640_zap`
- SQE firmware name: `a630_sqe.fw`
- GMEM size: 1 MiB
- A640-specific feature flags include RPMh, GPMU, content protection, I/O coherency, IFPC, preemption, ACD and LM.

The donor A6xx implementation also contains A640-specific GBIF, HWCG, ring-buffer/preemption and power-feature handling. This is evidence that the Xen donor knows the A640 hardware; it is not evidence that its complete driver builds on 5.10.

## Target compatibility findings

The target currently has no `drivers/gpu/msm/` KGSL directory and no `drivers/gpu/Kconfig`. Its GPU Makefile currently builds DRM/VGA and other existing GPU subsystems only.

The following headers/interfaces included by the Xen KGSL source were checked in the target and are absent:
- `include/linux/msm-bus.h`
- `include/linux/msm-bus-board.h`
- `include/linux/msm_adreno_devfreq.h`
- `include/linux/msm_kgsl.h`
- `include/soc/qcom/secure_buffer.h`
- `include/soc/qcom/boot_stats.h`
- `include/soc/qcom/scm.h`
- `include/linux/clk/qcom.h`

Additional incompatibility indicators:
- `kgsl_pwrctrl.c` and `kgsl_gmu.c` use legacy MSM bus scaling APIs/types (for example `msm_bus_scale_client_update_request`, `msm_bus_scale_register_client`, `msm_bus_scale_pdata`, and TCS helpers). The ACK target does not contain the corresponding MSM bus headers.
- `kgsl_iommu.c` depends on Qualcomm secure-buffer and KGSL-specific IOMMU interfaces that are absent from the target.
- `kgsl.c` includes the legacy ION interface (`linux/ion.h`), which does exist in the target. Its actual API usage still needs compile-time validation against the target ION implementation. The vendor boot-stat header (`soc/qcom/boot_stats.h`) is absent and needs a guarded replacement or a compatible implementation.
- The target has generic IOMMU and dma-buf headers, but the Xen source's Qualcomm SCM and Qualcomm clock helper include paths are absent; map those calls to the target's actual SCM/clock interfaces rather than adding duplicate vendor headers blindly.
- The target already has its own Qualcomm RPMh, SMMU/IOMMU, clock, regulator, SCM and devfreq implementations. They must be mapped to KGSL expectations rather than overwritten with 4.14 vendor implementations.
- The target DRM/MSM driver is not a substitute for KGSL where the installed Android userspace expects the KGSL device/ioctl ABI.

## Porting decision

Do **not** wire the 4.14 donor Makefile into the 5.10 build or enable `CONFIG_QCOM_KGSL` yet. The donor tree has a broad, coupled dependency surface; a file-only transplant would create a misleading "ported" state and is likely to fail compilation or fail at runtime.

Recommended port sequence:

1. Establish a 5.10-compatible KGSL core baseline and map its allocator, dma-buf, IOMMU, SCM, RPMh, devfreq and bus-vote interfaces to this ACK tree.
2. Port the Xen A640-specific pieces: A640 GPU identification/revision data, A6xx HWCG/GBIF/power/preemption logic, and the matching GMU firmware contract.
3. Integrate DT resources and firmware names for vayu, then verify the expected KGSL userspace ABI.
4. Build with `QCOM_KGSL=m` first, resolve compile/link issues, then enable it in the vayu config only after runtime validation.
5. Validate GPU probe, GMU boot, firmware loading, IOMMU mappings, KGSL device nodes/ioctls, frequency scaling, suspend/resume and graphics workloads.

## Validation status

- Donor tree and A640 support audited: yes.
- Full KGSL sources imported to target: no.
- 5.10 compatibility layer implemented: no.
- Kconfig/Makefile wiring: no.
- Kernel build: not run.
- Device boot / GPU runtime test: not run.

This document records an audit, not a claim of a completed or bootable KGSL port.
