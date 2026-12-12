# Galaxy S25 / SM-S931B bring-up

This branch is an isolated integration track. It does not change main.

## Target
- Device family: Samsung Galaxy S25, model SM-S931*
- SoC: Qualcomm SM8750
- Kernel build used for the external modules: `6.6.77-android15-8-None-abogkiS931BXXS6BYIF-4k`
- Kernel page size: 4 KB

## Safety status
- The Galaxy S25 detection path explicitly disables CDT writes in the app.
- Both the normal plan-based Key 7 operation and the empty/standalone-CDT enable path are blocked for detected Galaxy S25 devices.
- CDT backup and restore paths are not disabled by this guard. Do not attempt a restore unless an exact, verified stock backup exists.
- Key 7 = 1 is not a generic undervolt switch. In the upstream SunTuner design it asks boot firmware to use the SLT/ACD voltage-plan flow after reboot. Samsung S25 XBL/firmware support, CDT format, platform identity and recovery behavior have not been established.

## Kernel modules

The four Samsung-built modules from `SamsungS25BakaSu_SUSFS` have been imported into `kernel/prebuilt/sm8750/`, replacing the older SM8750 prebuilts.

The current directory contains exactly:
- `acd-observer.ko`
- `pvc-corr-ro.ko`
- `qcom-scmi-ro.ko`
- `stress-qos.ko`

The files came from the successful Samsung Actions build (run 49009729334). They were built using the exported S25 kernel build tree from run 49002460698, including its `Module.symvers`, and the matching Samsung kernel source headers for SCMI. The build reported AArch64 ELF modules and successful MODPOST. Their vermagic is:

```
6.6.77-android15-8-None-abogkiS931BXXS6BYIF-4k
```

The module source files in this branch match the SunTuner source commit pinned by the Samsung build workflow (`a49767904d41de1fded691839ad9f57f6a06f05c`). No source-code changes were made to the module implementations for Samsung hardware. This establishes that they were built against the target kernel ABI; it does NOT establish that their hardware assumptions are correct on the Galaxy S25.

### Hardware assumptions that still need read-only validation

- `sm8750_acd_observer.c` reads the APNS shared-memory region at `0x81f81000` and fixed offsets. Confirm that this address and layout are valid on the S25 before loading it.
- `sm8750_pvc_corr_ro.c` looks up specific SPMI device-tree paths, SIDs and PMIC register bases, and expects chip ID `0x1c11`. Confirm these against the S25 device tree and PMICs before relying on its output.
- `qcom-scmi-ro.c` expects two SCMI PERF domains with 16 states per domain on this platform path. It reports SCMI-derived frequency/power data; this is not a direct physical voltage measurement. Confirm the live protocol response before interpreting any voltage estimate.
- `sm8750_stress_qos.c` applies temporary frequency floor/ceiling QoS requests to policies obtained from CPUs 0 and 6. Do not load it until the S25 policy topology, accepted frequency values, and cleanup/rollback behavior have been verified.

Do not edit compiled `.ko` files directly. If read-only S25 diagnostics show that any address, register layout, protocol assumption, or CPU-policy mapping differs, update the corresponding source under `kernel/src/` and rebuild against the same exact target Kbuild tree and SCMI headers.

## Remaining bring-up work
1. Build the APK and inspect the packaged `assets/backend/modules/sm8750/` entries.
2. On the phone, collect compatibility information and validate the SCMI response and ACD/PVC hardware paths from read-only evidence.
3. Keep the QoS module unloaded until its sysfs interface, CPU-policy mapping, and rollback behavior are verified.
4. Confirm the Samsung firmware's CDT/XBL behavior from read-only evidence before considering any Key 7 write. Keep the Key 7 write guard in place until this is independently proven.

## Current limitation
This branch is a guarded bring-up, not a completed Samsung undervolting port. It must not be advertised as supporting undervolting on Galaxy S25 yet.
