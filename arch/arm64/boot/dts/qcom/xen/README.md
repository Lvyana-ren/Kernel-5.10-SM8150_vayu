# Xen downstream SM8150 DTS donor set

This directory contains the coherent SM8150 SoC and PMIC DTSI set imported from
`Lvyana-ren/Xen-Kernel`, branch `Xen`, for the Zerion vayu 5.10 port.

The donor is intentionally isolated under `arch/arm64/boot/dts/qcom/xen/`:
its labels and node layout are downstream-specific and must not be merged
blindly into the ACK 5.10 `sm8150.dtsi` namespace.

The board entry point `sm8150-xiaomi.dts` now includes this SoC set, the
Xiaomi base fragments, and the matching PM8150/PM8150B/PM8150L definitions.
The CI job builds that base DTB, builds the vayu plugin overlay, and uses
`fdtoverlay` to test that the overlay can actually be applied.

These files are a donor port, not proof of hardware correctness. Resolve any
5.10 binding/compiler incompatibilities against the driver implementation,
then validate the merged tree on vayu hardware before treating it as bootable.
