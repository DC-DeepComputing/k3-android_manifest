# ESWIN P550 Android 17 BSP manifest

Derived from [`DC-DeepComputing/k3-android_manifest`](https://github.com/DC-DeepComputing/k3-android_manifest)
(`fml13v05-android17`), adapted for the ESWIN EIC7X platform (HiFive Premier P550).

## Changes vs. RISE / K3

- Removed the `rise` remote and every RISE/K3-specific fork (`android_*`,
  `k3-android_*`); upstream AOSP `android17-release` projects are used instead.
- Removed `device/rise`, `vendor/rise` and the RISE post-sync repo hook.
- Added the `eswin` remote (`https://github.com/eswincomputing/`).
- `device/eswin` and `vendor/eswin` are local placeholder repositories in
  step 1, wired through `.repo/local_manifests/eswin_local.xml`.

## Manifest files

| Manifest | Workspace | Source selection |
| --- | --- | --- |
| `default.xml` | `android` | Stock AOSP `android17-release` (1090 projects) |
| `kernel-eswin.xml` | `kernel_p550` | Kleaf deps + `kernel/common` `android-mainline-riscv64` |
| `bootloader-eswin.xml` | `bootloaders_p550` | ESWIN U-Boot `release-EIC7X-2026.06`, OpenSBI `opensbi-1.3-EIC7X` |

## Step 1 checkout

```bash
BASE=/home/roma/eswin_android17
repo init -u git@github.com:DC-DeepComputing/k3-android_manifest.git -b eswin-android17
repo sync -j8
```
