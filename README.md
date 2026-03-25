# DM-Verity Props Spoof

KernelSU module that spoofs `partition.*.verified` props to `1` at boot.

Fixes the `partition.*.verified = 2` issue that can trigger integrity checks.

## Install

Flash the zip via KernelSU manager.

## What it does

After boot completes, uses `resetprop` to set:
- `partition.system.verified = 1`
- `partition.vendor.verified = 1`
- `partition.product.verified = 1`
- `partition.system_ext.verified = 1`
- `partition.odm.verified = 1`

## Compatibility

- KernelSU (any version with resetprop)
- Magisk (fallback resetprop path)
