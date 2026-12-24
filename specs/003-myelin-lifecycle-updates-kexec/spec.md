# Spec 003: Axonwall Day-2 Lifecycle, Atomic Updates & `kexec` vs Warm-Boot vs Cold-Boot Classifier

## 1. Purpose & Scope

This specification defines **`pkg/lifecycle`** and the Day-2 lifecycle CLI commands (`myelin boot-plan`, `myelin stage`, `myelin update`, `myelin commit`, `myelin rollback`). It governs atomic upgrades, hardware-watchdog-safe rollbacks, and deterministic transition classification (`live-reload`, `kexec`, `warm-boot`, `cold-boot`) across all five **Axonwall** deployment forms (`uki-compact`, `uki-dual-esp`, `ab`, `btrfs-snapper`, `zfs-zbm`) and **EluvixOS** snapshot layouts.

## 2. Core Contracts & Security Invariants

### 2.1 Five-Stage Atomic Update State Machine

| Stage | Command | Behavior & Safety Guarantee |
| :--- | :--- | :--- |
| `IDLE` | — | Host runs committed slot, Btrfs `@` subvolume, or ZFS `zroot/ROOT/<current>` `bootfs`. |
| `STAGED` | `myelin stage` | Streams and verifies SHA-256, detached signature, and PE/COFF Authenticode (`exit 4` on mismatch) into the standby target (`slot-b.efi` on `uki-compact`; standby `AXON_ESP_B` on `uki-dual-esp`; standby `axon_root_b` on `ab`; `@snapshots/<N>/snapshot` on `btrfs-snapper`; new Boot Environment `zroot/ROOT/<product>-<version>` with `@pre-upgrade` snapshot on `zfs-zbm`). Permanent default boot pointers (`BOOTX64.EFI`, UEFI `BootOrder`, `grubenv active_slot`, Btrfs default subvolume, `zpool bootfs`) MUST remain untouched. |
| `TRANSITIONING` | `myelin update` | Runs optional HA VRRP graceful demote (`POST /api/v1/ha/demote`), pets hardware watchdog to the full transition window, syncs filesystems, and executes the mode chosen by `ClassifyTransition`. |
| `PENDING_COMMIT` | (post-boot) | Bounded health gate (default `180s` from `ImageManifest.lifecycle.healthTimeoutSec`) verifies `nftActive && nftConfirmed`, Hub mTLS handshake or local `/api/v1/status` plus gateway reachability, and zero crash-loops across `autoStart: true` companions. Any hang or failed check triggers rollback to the untouched previous target. |
| `COMMITTED` | `myelin commit` | Atomically promotes permanent boot pointers (`BOOTX64.EFI` + `active-slot.json`, UEFI `BootOrder`, `grubenv active_slot`, Btrfs default subvol, or `zpool bootfs`), updates `consecutiveKexecCount` (`+1` on `kexec`, `0` on `warm-boot` or `cold-boot`), and prunes old snapshots beyond `keepSnapshots`. |

### 2.2 Deterministic 4-Tier Transition Classifier (`ClassifyTransition`)

1. **`live-reload`**: Selected solely when kernel, initrd, PID 1 binary, and embedded companions are unchanged (configuration-only mutation). Applies in-memory via netlink/`nftables` with deadman rollback.
2. **`kexec`** (`kexec_file_load(2)` — syscall `320` on `amd64`, `294` on `arm64` — followed by `LINUX_REBOOT_CMD_KEXEC` `0x45584543`):
   - **Default mode for Axonwall OS, kernel, and PID 1 updates** across all five layouts whenever no `warm-boot` or `cold-boot` trigger fires.
   - `uki-compact` / `uki-dual-esp`: loads signed `.efi` directly with `KEXEC_FILE_NO_INITRAMFS`.
   - `ab` / `btrfs-snapper` / `zfs-zbm`: loads `(vmlinuzFd, initrdFd, targetCmdline)` pointing at `root=LABEL=<standby>`, `rootflags=subvol=@snapshots/<N>/snapshot`, or `root=ZFS=zroot/ROOT/<be>`.
   - `ValidateKexecCmdline` rejects `axonwall.insecure_bootstrap=1`, `lockdown=none`, `lockdown=integrity` downgrade, LSM `lockdown` removal, `init=`, single-user/emergency runlevels, newlines, and cmdlines exceeding `4096` bytes with exit code `2`.
   - Firmware boot pointers stay on the old slot during `kexec`, so any hardware watchdog reset automatically boots the previous image.
3. **`warm-boot`** (`LINUX_REBOOT_CMD_RESTART` using one-shot `BootNext`, `grubenv next_slot`, or ZBM `org.zfsbootmenu:active=oneshot`): Mandatory whenever ANY trigger holds:
   - `tpm2PcrPolicyChanged`: LUKS2 + TPM 2.0 (`PCR 0+2+7`) auto-unlock is active and Secure Boot keys, shim, UKI signing certificate, or PCR policy changed (`kexec` skips UEFI PCR reset and re-extension).
   - `bootloaderOrPartitionChanged`: Update replaces ZFSBootMenu UKI EFI, GRUB EFI binary, or GPT layout metadata.
   - `earlyMicrocodeOrIommuChanged`: CPU microcode payload or early ACPI/IOMMU kernel flags (`intel_iommu`, `amd_iommu`, `pci=`) changed.
   - `kexecUnsafeDriverActive`: Host runs active `vfio-pci` passthrough, changes SR-IOV VF count, or loads a driver listed in `ImageManifest.lifecycle.kexecUnsafeDrivers`.
   - `kexecUnavailable`: `kernel.kexec_load_disabled == 1` or kernel lacks `CONFIG_KEXEC_FILE`.
   - `consecutiveKexecLimitReached`: `consecutiveKexecCount >= maxConsecutiveKexec` (default `5`), forcing periodic firmware and ECC memory re-initialization.
4. **`cold-boot`** (full power-rail loss: `LINUX_REBOOT_CMD_POWER_OFF` plus out-of-band BMC Redfish/IPMI `PowerCycle` or PDU webhook, or exit code `5` with `ACTION_REQUIRED: COLD_BOOT` when no BMC driver is configured): Mandatory whenever ANY trigger holds:
   - `systemFirmwareCapsuleStaged`: UEFI BIOS, BMC, Intel ME, AMD PSP, or CPLD/FPGA update capsule staged requiring full rail latch.
   - `peripheralAuxPowerResetRequired`: NIC, NVMe, or HBA firmware flash marked `resetAction: power-cycle` (`3.3Vaux` PCIe auxiliary rail must drop).
   - `memoryEncryptionOrTpmLatch`: AMD SEV-SNP, Intel TDX, or SME DRAM encryption key rotation or TPM physical-presence clear latch.
   - `pcieBusWedged`: `myelin probe --health` detects unrecoverable PCIe AER fatal state or `D3cold` device lockup unresponsive to secondary-bus reset.

## 3. Worked Input/Output Examples

```repospec-example
id: spec003-boot-plan-kexec
title: Select kexec by default for standard zfs-zbm kernel and PID 1 upgrade
command: ./bin/myelin
args: ["boot-plan", "--current", "testdata/state-zfs-zbm-0282.json", "--update", "testdata/update-0283.yaml", "--json"]
expectedExitCode: 0
expectedStdoutContains: "\"mode\": \"kexec\""
```

```repospec-example
id: spec003-boot-plan-warm-tpm2
title: Escalate to warm-boot when TPM 2.0 LUKS signing certificate changes
command: ./bin/myelin
args: ["boot-plan", "--current", "testdata/state-tpm2-luks.json", "--update", "testdata/update-cert-rotate.yaml", "--json"]
expectedExitCode: 0
expectedStdoutContains: "tpm2PcrPolicyChanged"
```

```repospec-example
id: spec003-boot-plan-cold-nic-fw
title: Escalate to cold-boot when NIC firmware requires PCIe aux power cycle
command: ./bin/myelin
args: ["boot-plan", "--current", "testdata/state-zfs-zbm-0282.json", "--update", "testdata/update-nic-fw-cold.yaml", "--json"]
expectedExitCode: 0
expectedStdoutContains: "\"mode\": \"cold-boot\""
```

```repospec-example
id: spec003-reject-lockdown-downgrade
title: Reject kexec cmdline override attempting lockdown=none with exit code 2
command: ./bin/myelin
args: ["boot-plan", "--current", "testdata/state-zfs-zbm-0282.json", "--update", "testdata/update-0283.yaml", "--cmdline-override", "quiet lockdown=none"]
expectedExitCode: 2
expectedStderrContains: "lockdown"
```

### Example 1: Standard `zfs-zbm` Upgrade Selects `kexec`
- **Input**: `myelin boot-plan --current testdata/state-zfs-zbm-0282.json --update testdata/update-0283.yaml --json`
- **Output (stdout)**: `{"apiVersion":"myelin.axonwall.io/v1alpha1","kind":"BootTransitionPlan","mode":"kexec","target":"root=ZFS=zroot/ROOT/axonwall-0.28.3","reasons":["defaultKexecEligible"],"consecutiveKexecAfter":2}`
- **Exit code**: `0`.

### Example 2: TPM 2.0 Signing Rotation Escalates to `warm-boot`
- **Input**: `myelin boot-plan --current testdata/state-tpm2-luks.json --update testdata/update-cert-rotate.yaml --json`
- **Output (stdout)**: `{"mode":"warm-boot","oneShotPointer":"zbm-oneshot","reasons":["tpm2PcrPolicyChanged"],"consecutiveKexecAfter":0}`
- **Exit code**: `0`.

### Example 3: Active `vfio-pci` Passthrough Escalates to `warm-boot`
- **Input**: `myelin boot-plan --current testdata/state-vfio-active.json --update testdata/update-0283.yaml --json`
- **Output (stdout)**: `{"mode":"warm-boot","reasons":["kexecUnsafeDriverActive:vfio-pci"],"consecutiveKexecAfter":0}`
- **Exit code**: `0`.

### Example 4: Peripheral Firmware Reset Escalates to `cold-boot` (No BMC Driver)
- **Input**: `myelin update --unattended --update testdata/update-nic-fw-cold.yaml`
- **Output (stderr)**: `ACTION_REQUIRED: COLD_BOOT (reasons: peripheralAuxPowerResetRequired). One-shot target staged; remove and restore AC/DC power.`
- **Exit code**: `5`.

### Example 5: Reject Kernel Lockdown Downgrade in `kexec` Cmdline
- **Input**: `myelin boot-plan --current testdata/state-zfs-zbm-0282.json --update testdata/update-0283.yaml --cmdline-override "quiet lockdown=none"`
- **Output (stderr)**: `Validation error: refusing to weaken kernel lockdown via kexec override`
- **Exit code**: `2`.

## 4. Edge & Error Cases

- **Premature pointer overwrite**: Any call to `myelin commit` when host state is not `PENDING_COMMIT` fails closed with exit code `1`.
- **Missing or invalid signature during `stage`**: Reject before writing to the standby slot or snapshot and exit `4`.
- **Expired `PENDING_COMMIT` health gate**: If any health check fails past `healthTimeoutSec`, trigger automatic rollback to the untouched previous default target (via `kexec` or `warm-boot`).
- **Multiple simultaneous triggers**: Always select the highest-severity tier (`cold-boot` > `warm-boot` > `kexec` > `live-reload`) and emit every triggered reason in sorted order.
- **No BMC driver configured on `cold-boot`**: Never silently downgrade `cold-boot` to `warm-boot`; stage the one-shot target and exit `5`.
- **Rollback command safety**: `myelin rollback` verifies the previous slot/snapshot/BE exists and passes integrity checks before switching pointers or triggering transition.

## 5. Anti-Erosion & Module Boundaries

- **Pure State Machine & Classifier (`pkg/lifecycle`)**: `ClassifyTransition`, `ValidateKexecCmdline`, and state transition guards execute purely in memory with zero root privileges or reboot syscalls.
- **OS Adapter Isolation**: Platform-specific syscall wrappers (`kexec_file_load(2)` for `amd64`/`arm64`, `LINUX_REBOOT_CMD_KEXEC`, `BootNext` efivar writes, BMC Redfish/IPMI clients) live behind narrow interfaces so tests inject mocks cleanly.
- **Function Cohesion (`<= 80` lines)**: Keep trigger evaluation, cmdline validation, staging per layout, health-gate verification, and pointer promotion decomposed into small, cohesive functions.
