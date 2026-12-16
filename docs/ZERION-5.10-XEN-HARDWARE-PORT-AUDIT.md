# Zerion 5.10 / Xen 4.14 Hardware Port Audit

## Scope and rule

Target: Linux 5.10.272, SM8150 / Poco X3 Pro (vayu).
Donor: `Lvyana-ren/Xen-Kernel`, branch `Xen` (Linux 4.14 downstream).

Port policy:
1. Keep the Linux 5.10 implementation when the same subsystem and hardware path exist.
2. Translate the Xen DT/API contract to the 5.10 binding rather than copying obsolete node names.
3. Port a donor implementation only when 5.10 has no usable implementation.
4. Never add empty phandles or dummy devices merely to make dtc pass.
5. A successful build is not runtime proof; each block still needs probe/boot validation.

## Current mapping

| Xen 4.14 item | Linux 5.10 status / mapping | Action in this pass |
|---|---|---|
| SM8150 CPU, GCC, RPMh, interconnect, SPMI arbiter, TLMM, UFS and base SoC | Native SM8150 DTSI exists and is preferred | Retained native `sm8150.dtsi`; no wholesale donor SoC replacement |
| Firmware Android metadata (`shared_meta`, `android_q_fstab`) | No corresponding native nodes or generic kernel consumer in this target | Removed downstream-only overlay references; retain normal Android userspace fstab flow |
| `firmware` boot device metadata | Native `/firmware` node exists but has no downstream label | Use absolute node path `&{/firmware}` |
| Xen reserved-memory labels `pil_adsp_mem`, `pil_modem_mem`, `pil_video_mem`, `pil_slpi_mem`, `pil_ipa_fw_mem`, `pil_ipa_gsi_mem`, `pil_gpu_mem`, `pil_spss_mem`, `pil_cdsp_mem` | Native 5.10 uses `adsp_mem`, `mpss_mem`, `venus_mem`, `slpi_mem`, `ipa_fw_mem`, `ipa_gsi_mem`, `gpu_mem`, `spss_mem`, `cdsp_mem` | Remapped overrides to native phandles and retained vayu donor carveout addresses/sizes |
| `xbl_dump_mem` | Native `xbl_mem` already reserves the same physical range | Do not add a duplicate overlapping carveout |
| `disp_rdump_memory` | No matching node in native 5.10 base | Removed downstream-only status override |
| `qcom_seecom`, `qcom_smcinvoke` | Their downstream consumers are not present in the current 5.10 tree | Removed dangling phandle edits; secure-service driver port remains separate work if required |
| `qcom,rmtfs_sharedmem` | Native `rmtfs_mem` / `qcom,rmtfs-mem` already exists | Prefer native RMTFS node; remove duplicate downstream shared-memory child |
| RPMh regulator tree | Target had no SM8150 RPMh rail definitions matching Xen labels | Ported Xen `sm8150-regulator.dtsi`; removed its AOP-only EBI cooling-device child because target has no `qmp_aop` phandle; existing 5.10 `apps_rsc` path is retained |
| PM8150 L13 rail | Xen label `pm8150_l13` is supplied by RPMh regulator DTSI | Added regulator DTSI before Xiaomi's L13 voltage override |
| Touch/NFC/quad auxiliary PCM pin states | Native 5.10 TLMM controller exists; board-specific states were absent | Added only the required Vayu states to `sm8150-vayu-pinctrl.dtsi`; kept native TLMM controller |
| CCI/camera | Native 5.10 target lacks Xen `qcom,cci` nodes, CAMCC driver and downstream camera framework/driver set; direct DTS import would also need Titan GDSC/SMMU dependencies | Not papered over with dummy labels. Xiaomi CCI timing overlay is temporarily not included until CCI/CAMSS and CAMCC are ported. A modern SM8150 CAMSS series provides a potential backport reference, but is a multi-file driver/DTS port rather than a label-only fix |
| PCIe | Native 5.10 `pcie-qcom.c` has no SM8150 match; Xen uses downstream `qcom,pci-msm` and a 205 KB `pci-msm.c` tied to legacy MSM bus, IPC logging and `msm_pcie` interfaces absent from target | Not connected yet. Must port the driver or backport the matching SM8150 DWC/PHY implementation and DTS as a coherent unit |
| Audio / SLIMbus | Downstream audio/SLIMbus nodes are present in the target tree and have already been ordered before consumers | Retained; still requires runtime probe validation |
| GENI QUPv3 I2C | Target native GENI driver exists; previous pass added a minimal wrapper/SE4 node for FSA4480 | Compile-oriented initial node only; audit interconnect, DMA, pinctrl, clocks and wrapper resources before treating it as runtime-ready |

## Files changed in this pass

- `arch/arm64/boot/dts/qcom/xiaomi/base/sm8150.dtsi`
  - Converted unsupported downstream labels to native node paths/phandles.
  - Removed downstream-only Android metadata/QSEECom/RMTFS/ramdump edits that have no matching target nodes.
  - Removed the CCI timing overlay include until the missing camera stack is ported.
- `arch/arm64/boot/dts/qcom/sm8150-regulator.dtsi`
  - Added the Xen SM8150 RPMh regulator tree with the target-incompatible AOP EBI cooling child omitted.
- `arch/arm64/boot/dts/qcom/sm8150-vayu-pinctrl.dtsi`
  - Added Vayu touch, NFC and quad auxiliary PCM states under native `&tlmm`.
- `arch/arm64/boot/dts/qcom/sm8150-xiaomi.dts`
  - Includes regulator and Vayu pin states before Xiaomi overlays.
- `arch/arm64/boot/dts/qcom/xiaomi/base/sm8150-pinctrl.dtsi`
  - Removed PCIe pin-state deletion directives while the PCIe implementation is not yet ported.

## Remaining port work (not declared complete)

1. PCIe: select the correct SM8150 implementation for 5.10, port/adapt its driver, PHY, clocks, interconnect/IOMMU dependencies and Vayu lane/pinctrl configuration; then restore the Xiaomi PCIe overlay.
2. Camera: port the SM8150 CCI/CAMSS/CSIPHY/CSID/VFE path, CAMCC dependencies, SMMU contexts and board sensor data; translate downstream properties to the 5.10 driver/bindings where possible.
3. Secure services: determine whether Vayu ROMs require downstream QSEECom/SMCInvoke drivers beyond native SCM/TEE; only restore their nodes with matching 5.10 drivers.
4. GENI I2C: compare the added QUPv3 wrapper with 5.10's GENI probe/resource requirements and complete all required interconnect/DMA/pinctrl data.
5. Build DTB/DTBO after each coherent subsystem port, then validate boot and runtime probes on device.

## Validation status

The failure in run `49816394432` was produced from commit `eadfda3056ed2ff91a27012cf68db80775031be5`, before this mapping pass. It reported dangling downstream phandles in Xiaomi base DTSI. This document records the first adaptation pass; it does not claim a successful DTB build or device boot. The next Actions run is the validation gate for the changes above.
