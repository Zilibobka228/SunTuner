# Galaxy S25 / SM-S931B bring-up

This branch is an isolated integration track. It does not change `main`.

## Target
- Device family: Samsung Galaxy S25, model SM-S931*
- SoC: Qualcomm SM8750
- Kernel build used for the external modules: `6.6.77-android15-8-None-abogkiS931BXXS6BYIF-4k`
- Kernel page size: 4 KB

## How upstream undervolting works

SunTuner does not apply a live voltage offset from Android. On the upstream-verified OnePlus 13, it:
1. Reads and backs up the original CDT partition.
2. Writes Platform Key 7 = 1 and verifies the complete CDT image.
3. Reboots. The boot firmware runs its early SLT/ACD flow and constructs the per-frequency voltage plan.
4. Reads the SCMI PERF plan to compare the resulting values with a saved stock baseline.
5. Restores the exact original CDT backup and reboots to undo the change.

The removed manual SLT/APNS trigger is not part of this flow. Re-triggering ACD manually after boot is not equivalent and can cause clock stretching. The README's OnePlus 13 results do not establish that Samsung's XBL understands the same Key 7 or CDT layout.

## Safety status on Galaxy S25

- The normal plan-based Key 7 operation and the empty/standalone-CDT enable path are blocked in the app.
- The root controller independently rejects `cdt_enable` on the Galaxy S25.
- Clean-fallback CDT restoration is blocked on the Galaxy S25. An exact, matching original backup is required for any restore.
- Do not attempt a restore unless the backup is verified to belong to this exact phone and current CDT partition.
- Samsung S25 XBL/firmware support, CDT format, platform identity, SLT/ACD invocation and recovery behavior have not been established.

## Kernel modules

The four Samsung-built modules from `SamsungS25BakaSu_SUSFS` have been imported into `kernel/prebuilt/sm8750/`, replacing the older SM8750 prebuilts. The directory contains exactly:
- `acd-observer.ko`
- `pvc-corr-ro.ko`
- `qcom-scmi-ro.ko`
- `stress-qos.ko`

The files came from Samsung Actions run `49009729334`, using the exported S25 Kbuild tree from run `49002460698`, including its `Module.symvers`, and the matching Samsung SCMI headers. The build reported AArch64 ELF modules and successful MODPOST. The modules' vermagic is:

```
6.6.77-android15-8-None-abogkiS931BXXS6BYIF-4k
```

The module source files match the SunTuner commit pinned by the Samsung build workflow (`a49767904d41de1fded691839ad9f57f6a06f05c`). They were built against the target kernel ABI, but that does not prove the hardware assumptions are valid on the Galaxy S25.

### Current S25 controller policy

- Only `qcom-scmi-ro.ko` may be selected, and only when both the exact kernel release above and 4 KB page size match.
- The SCMI module sends read-only protocol queries (version, attributes and performance levels); it does not set a voltage or performance level.
- SCMI voltage conversion is deliberately disabled for `PLAN_MODEL SM8750`. The S25 power-to-voltage coefficient is not known, so the app must not display guessed millivolts.
- The controller does not auto-load `acd-observer.ko` or `pvc-corr-ro.ko` on this device.
- `stress-qos.ko` is not selectable on this device. Benchmark start is blocked until CPU policy topology and cleanup behavior are validated.

### Hardware assumptions requiring read-only validation

- `sm8750_acd_observer.c` reads APNS shared memory at `0x81f81000` and fixed offsets. Confirm this address and layout against S25 firmware before considering the observer.
- `sm8750_pvc_corr_ro.c` uses fixed SPMI device-tree paths, SIDs and PMIC register bases and expects chip ID `0x1c11`. Confirm these against the S25 device tree and PMICs.
- `qcom-scmi-ro.c` expects two SCMI PERF domains with 16 states per domain on this platform path. Its output is SCMI-reported frequency/power data, not a direct PMIC voltage measurement. Confirm the live protocol response before interpreting it.
- `sm8750_stress_qos.c` applies temporary frequency floor/ceiling requests to policies obtained from CPUs 0 and 6. Confirm S25 policy membership, accepted frequencies and the full rollback path before enabling it.

Do not patch compiled `.ko` files. If diagnostics show a different address, register layout, protocol shape or CPU-policy mapping, change the relevant source under `kernel/src/` and rebuild against the exact exported S25 Kbuild tree and matching SCMI headers.

## What is still required for undervolting

1. Collect the S25 compatibility package: active-slot UEFI/XBL/XBL_CONFIG, readable kernel config, CDT metadata and boot/kernel log excerpts.
2. Establish the actual S25 CDT binary layout and platform identity from the phone's own firmware. Identify whether its XBL looks up Platform Key 7 and whether the same SLT/ACD voltage-plan path exists.
3. Validate the read-only SCMI response and whether it represents the active CPU frequency domains. Establish the S25-specific power coefficient or another reliable voltage measurement path; do not infer it from OnePlus data.
4. Confirm the APNS address/format and PMIC SPMI paths before loading their observers.
5. Verify CPU policy topology and QoS add/remove semantics before re-enabling benchmarking.
6. Only after independent confirmation of Key 7 semantics and a tested recovery path should a separately reviewed CDT write implementation be considered.

## Current limitation

This branch is a guarded diagnostic bring-up, not a completed Samsung undervolting port. It must not be advertised as supporting undervolting on Galaxy S25 yet. No Key 7 write, CDT modification, ACD trigger or QoS module load is authorized by the current state.
