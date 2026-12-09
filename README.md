# How do I submit patches to Android Common Kernels

1. BEST: Make all of your changes to upstream Linux. If appropriate, backport to the stable releases.
   These patches will be merged automatically in the corresponding common kernels. If the patch is already
   in upstream Linux, post a backport of the patch that conforms to the patch requirements below.
   - Do not send patches upstream that contain only symbol exports. To be considered for upstream Linux,
additions of `EXPORT_SYMBOL_GPL()` require an in-tree modular driver that uses the symbol -- so include
the new driver or changes to an existing driver in the same patchset as the export.
   - When sending patches upstream, the commit message must contain a clear case for why the patch
is needed and beneficial to the community. Enabling out-of-tree drivers or functionality is not
not a persuasive case.

2. LESS GOOD: Develop your patches out-of-tree (from an upstream Linux point-of-view). Unless these are
   fixing an Android-specific bug, these are very unlikely to be accepted unless they have been
   coordinated with kernel-team@android.com. If you want to proceed, post a patch that conforms to the
   patch requirements below.

# Common Kernel patch requirements

- All patches must conform to the Linux kernel coding standards and pass `script/checkpatch.pl`
- Patches shall not break gki_defconfig or allmodconfig builds for arm, arm64, x86, x86_64 architectures
(see  https://source.android.com/setup/build/building-kernels)
- If the patch is not merged from an upstream branch, the subject must be tagged with the type of patch:
`UPSTREAM:`, `BACKPORT:`, `FROMGIT:`, `FROMLIST:`, or `ANDROID:`.
- All patches must have a `Change-Id:` tag (see https://gerrit-review.googlesource.com/Documentation/user-changeid.html)
- If an Android bug has been assigned, there must be a `Bug:` tag.
- All patches must have a `Signed-off-by:` tag by the author and the submitter

Additional requirements are listed below based on patch type

## Requirements for backports from mainline Linux: `UPSTREAM:`, `BACKPORT:`

- If the patch is a cherry-pick from Linux mainline with no changes at all
    - tag the patch subject with `UPSTREAM:`.
    - add upstream commit information with a `(cherry picked from commit ...)` line
- If the patch requires any changes from the upstream version, tag the patch with `BACKPORT:` instead of `UPSTREAM:`.

## Requirements for other backports: `FROMGIT:`, `FROMLIST:`

- If the patch has been merged into an upstream maintainer tree, tag the patch subject with `FROMGIT:` and record the source commit and repository.
- If the patch has been submitted to LKML but not accepted into a maintainer tree, tag it `FROMLIST:` and include a `Link:` tag.

## Requirements for Android-specific patches: `ANDROID:`

- If the patch fixes an Android-specific bug, tag the patch subject with `ANDROID:` and include a `Fixes:` tag.
- If the patch is a new Android-specific feature, tag it `ANDROID:` and include the relevant bug reference when available.

---

# Kernel-5.10-SM8150_vayu project notes

Personal project and experimental work exploring a Linux 5.10 kernel port for the SM8150-based vayu platform.

I am working on this project in a limited environment. If anyone feels offended or has concerns about this project, please send me a message. All issues can be discussed openly, and I am willing to work toward a resolution.

## Licensing

This repository contains Android Common Kernel / Linux kernel source. The kernel source remains subject to its applicable upstream licensing terms, including the `COPYING` file and per-file SPDX identifiers. The Apache License 2.0 text is provided separately as `LICENSE-APACHE` and applies only to original project materials that explicitly identify themselves as being licensed under Apache-2.0. It does not relicense the Linux or Android Common Kernel source.
