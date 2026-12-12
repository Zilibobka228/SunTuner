# Galaxy S25 / SM-S931B bring-up

This branch is an isolated integration track. It does not change main.

## Target
- Device family: Samsung Galaxy S25, model SM-S931*
- SoC: Qualcomm SM8750
- Kernel build used for the external modules: 6.6.77-android15-8-None-abogkiS931BXXS6BYIF-4k

## Safety status
- The Galaxy S25 detection path explicitly disables CDT writes in the app.
- Both the normal plan-based Key 7 operation and the empty/standalone-CDT enable path are blocked for detected Galaxy S25 devices.
- CDT backup and restore paths are not disabled by this guard. Do not attempt a restore unless an exact, verified stock backup exists.
- Key 7 = 1 is not a generic undervolt switch. In the upstream SunTuner design it asks boot firmware to use the SLT/ACD voltage-plan flow after reboot. Samsung S25 XBL/firmware support, CDT format, platform identity and recovery behavior have not been established.

## Kernel modules
The four Samsung-built modules were produced in the separate SamsungS25BakaSu_SUSFS repository. The current files under kernel/prebuilt/sm8750/ in this repository are pre-existing prebuilts and have NOT been replaced by that build.

Expected Samsung module set:
- acd-observer.ko
- pvc-corr-ro.ko
- qcom-scmi-ro.ko
- stress-qos.ko

Before replacing the prebuilts, verify each module's ELF architecture, exact vermagic, symbol-version compatibility, license, dependencies and SHA-256 against the exported Samsung Kbuild tree. The ACD/PVC modules contain device-specific read paths; the QoS module changes CPU frequency constraints. A successful compile alone is not runtime validation.

## Remaining bring-up work
1. Import the four exact .ko files from the successful Samsung Actions artifact into this branch, replacing only the matching SM8750 prebuilt files.
2. Build the APK and inspect the packaged assets/backend/modules/sm8750/ entries.
3. On the phone, first collect a compatibility report and read-only SCMI/ACD/PVC diagnostics. Do not load the QoS module until its sysfs interface and rollback behavior are verified.
4. Confirm the Samsung firmware's CDT/XBL behavior from read-only evidence before considering any Key 7 write. Keep the Key 7 write guard in place until this is independently proven.

## Current limitation
This branch is a guarded bring-up, not a completed Samsung undervolting port. It must not be advertised as supporting undervolting on Galaxy S25 yet.