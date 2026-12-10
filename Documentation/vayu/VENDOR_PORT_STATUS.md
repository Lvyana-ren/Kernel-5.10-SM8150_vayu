# Vayu / Xiaomi vendor support port status

Target: ACK Linux 5.10 branch `5.10` (reported kernelversion: 5.10.272)  
Working branch: `5.10-vayu-xiaomi-port`  
Donor: `Lvyana-ren/Xen-Kernel`, branch `Xen` (Linux 4.14.357)

## Scope and compatibility rule

This branch stages Vayu device support and Xiaomi/QTI vendor driver sources missing from the ACK target. The Xen donor is an Android vendor 4.14 tree; its drivers are **not assumed to be source-compatible with Linux 5.10**. Existing ACK implementations (SM8150 clocks, RPMh core, UFS, generic TSENS, DRM MSM) are retained unless a concrete gap is demonstrated.

No proprietary userspace blobs, firmware binaries, or MIUI/HyperOS APKs are copied. Only source files and device-tree/configuration data present in the GPL kernel donor are staged.

## Imported device tree

- `sm8150-xiaomi.dts`, `vayu-sm8150-overlay.dts`
- Xiaomi SM8150 base DTSI: audio, camera, PCIe, pinctrl, regulator, Trusty, reserved-memory/device setup
- Vayu overlay: device-specific pinctrl, camera sensors, battery profiles, charger/PMIC configuration
- Xiaomi common overlay: PMIC, display/panel, audio, thermal, SMB1390 dependencies
- Xiaomi panel DTSI files referenced by the common display overlay

The QCOM DTS Makefile now lists `sm8150-xiaomi.dtb` and the plugin overlay source as `vayu-sm8150-overlay.dtb`. ACK 5.10's current generic DTS build rules do not expose a separate `dtbo-y` target here; packaging this plugin DTB as the device's final DTBO artifact remains a build-workflow task.

## Imported Xiaomi / Android vendor drivers

| Area | Imported source | Integration state |
|---|---|---|
| Xiaomi Touchfeature | `drivers/input/touchscreen/xiaomi/` | Kconfig + Makefile wired; not enabled in defconfig |
| Xiaomi SPI touch arbitration | `spi-xiaomi-tp.c/.h` | Kbuild wired through `SPI_XIAOMI_TP` |
| Novatek NT36xxx | `drivers/input/touchscreen/nt36672c/` | Kconfig + Makefile wired; legacy early-suspend guarded; generic FB notifier fallback selected |
| Xiaomi touch common interface | `tp_common.c`, `linux/input/tp_common.h` | Kbuild wired |
| FPC fingerprint | `drivers/input/fingerprint/fpc_vayu/` | Kconfig + Makefile wired; vendor DRM notifier replaced with FB notifier |
| Goodix TA fingerprint | `drivers/input/fingerprint/goodix_ta_vayu/` | Kconfig + Makefile wired |
| AW8697 haptics | `drivers/input/misc/aw8697_haptic_xm/` | Kconfig + Makefile wired; not enabled in defconfig |
| Xiaomi keyboard | `drivers/input/misc/xiaomi_keyboard/` | Kconfig + Makefile wired; notifier adapted to FB events |

The vendor-specific options are available in Kconfig but are not turned on by the GKI defconfig. Each driver still needs a 5.10 build test and runtime validation before enabling it.

## Imported QTI thermal / BCL support

Added vendor Kconfig and Kbuild entries plus source for:
- LMH/DCVS and debug support
- QTI virtual thermal sensors
- AOP regulator cooling device
- QMI cooling devices and QMI thermal sensors
- PMIC5 BCL, BCL SoC sensor, optional BCL peripheral control
- ADC thermal monitor
- Regulator, CX iPeak, RPM-SMD and bus-scaling cooling-device sources

These options are staged but disabled by default. Some dependencies are absent or differ in ACK 5.10 (for example legacy MSM bus scaling / RPM-SMD interfaces); source-level adaptation is still required. ACK's existing TSENS v1/v2 implementation is retained; no 4.14 TSENS implementation was substituted.

Also staged QTI run-queue statistics (`QCOM_RUN_QUEUE_STATS`) with its header and Kconfig/Makefile wiring.

## Explicitly incomplete / not validated yet

1. **KGSL / Adreno 640** — staged the complete 132-file KGSL tree from a Linux 5.10.226 OnePlus SM8450 source, including explicit A640 support. Added QCOM ARM SMMU/io-pgtable helpers, SCM aperture APIs, Kconfig/Kbuild wiring and KGSL-compatible GPU/GMU DT match strings. QCOM GPU branch retention flag writes are implemented for SM8150 GPUCC but need hardware validation; secure dma-buf VMID validation is unavailable and A640 firmware binaries are not included. KGSL is not enabled in defconfig and has not been built or boot-tested. Xen branch `Xen` remains the Vayu-specific tuning reference.
2. **LN8000 / BQ2597x charge-pump drivers** — source is staged from `Jebaitedneko/android_kernel_xiaomi_vayu` branch `caf` (Linux 4.14.190), a vayu-specific donor. The LN8000 driver's unused `cp_qc30.h` include was removed to separate the physical IC driver from charge policy; the BQ2597x OF modalias table was enabled. Dedicated 5.10 Kconfig/Kbuild wiring is present, but both drivers remain disabled pending compile/API review.
3. **Xiaomi charge policy / USB-PD stack** — `cp_qc30`, `pd_policy_manager`, `xiaomi,cp-qc30` and `xiaomi,usbpd-pm` are still not ported. The Qualcomm PMIC voter API/framework has now been staged from the Linux 5.10.226 OnePlus SM8450 source, but the Xiaomi policy layer still needs its custom power-supply properties and API dependencies mapped into ACK 5.10. Do not enable the charge-policy DTS nodes as proof of working fast charging.
4. **OneWire / DS28E16 battery authentication** — the vayu DTS declares `xiaomi,onewire_gpio` and `maxim,ds28e16`, but the DS28E16 donor driver exposes Xiaomi-specific `POWER_SUPPLY_PROP_*` values not present in the ACK target. The OneWire driver also performs direct GPIO-register MMIO based on DTS-provided physical addresses. These require a deliberate ABI and address-safety review before porting; they are not copied as-is.
5. **Audio techpack** — Xen has a Qualcomm `techpack/audio` implementation and MIUS include path; ACK target has no corresponding techpack tree. A full audio techpack port is separate work, not a few codec files.
6. **Camera / vendor display stack** — Vayu camera/display DTS is staged, but the matching Qualcomm camera and SDE vendor implementation has not yet been ported. The ACK DRM MSM driver is not assumed to be a drop-in replacement for the Xen vendor stack.
7. **QTI RPMh API / System PM and legacy MSM bus scaling** — ACK has its own RPMh implementation. The Xen vendor API and legacy bus-scaling subsystem need interface mapping rather than direct replacement.
8. **Final Vayu defconfig** — the Xen 4.14 `vayu_defconfig` is a reference only. It must not be copied wholesale over the ACK 5.10 GKI configuration. Vendor symbols should be enabled incrementally after successful compilation.

## Validation status

- Source files copied from the named Xen branch: yes
- LN8000 and BQ2597x charger source staged from a separate vayu donor: yes; compile/runtime validation pending
- Qualcomm PMIC voter API/framework staged from Linux 5.10.226 OnePlus SM8450 donor: yes; config disabled until policy integration
- Kconfig / Makefile integration for staged groups: partial, see tables above
- ACK 5.10 build: **not run**
- DTB / overlay compilation: **not run**
- Device boot / hardware validation: **not run**

This branch is a staged porting baseline, not a boot-ready kernel release.
