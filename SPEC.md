# Myelin — System Specification

> **Governance Notice:** This specification lives in the dedicated tamper-isolated [`axonwall/myelin-spec`](https://github.com/axonwall/myelin-spec) repository mounted at `.spec-repo` inside [`axonwall/myelin`](https://github.com/axonwall/myelin). In Code Mode, AI coding agents MUST treat this file and `specs/*/spec.md` as immutable contracts. To propose changes, switch to Spec Mode (`repospec mode spec --branch spec/<feature>`).

## 1. System Overview & Package Architecture

**Myelin** (`github.com/axonwall/myelin`) is a pure-Go (`CGO_ENABLED=0`), static, manifest-driven disk provisioner and Day-2 lifecycle engine shared by the **Axonwall** and **EluvixOS** ecosystems. It separates **Payload**, **Root/Boot Layout**, **Storage Geometry**, and **Update Transitions** into orthogonal layers compiled through a single `StorageGraph` IR and a deterministic `BootTransitionPlan`, replacing the 4,987-line POSIX shell `axonwall-install` script and unifying the Go installer TUI (`installer_tui.go` and `selective_partition.go`).

| Product Family | Supported Layouts in `ImageManifest` | Guided Default (`>= 128 GiB` Disk) | Bootloader Targets |
| :--- | :--- | :--- | :--- |
| **Axonwall** (`axonwall/*`) | `uki-compact`, `uki-dual-esp`, `ab` (Dual-Root A/B), `btrfs-snapper` (full snapshot history), `zfs-zbm` (enterprise mirror/RAIDZ + ZFSBootMenu snapshots) | `zfs-zbm` (or `btrfs-snapper`): `512 MiB` ESP + `64 GiB` snapshot root + `swap` (`min(RAM, 16 GiB)`, floor `4 GiB`) + remainder `ZFS tank`; `uki-dual-esp` for `edge-uki` | `direct-uki-esp`, `grub-efi-bios`, `grub-btrfs`, `zfsbootmenu-uki` |
| **EluvixOS** (`Eluvixos/*`) | `ext4-root` (explicit opt-in Debian root `/` on `ext4`), `btrfs-snapper` (Btrfs + Snapper + `grub-btrfs`), `zfs-zbm` (OpenZFS `zroot` + ZFSBootMenu) | Snapshot-first `btrfs-snapper` or `zfs-zbm`: `512 MiB` ESP + `64 GiB` snapshot root + `swap` (`min(RAM, 16 GiB)`, floor `4 GiB`) + remainder `ZFS tank` | `grub-efi-bios`, `grub-btrfs`, `zfsbootmenu-uki` |

| Package / Binary | Responsibility |
| :--- | :--- |
| `cmd/myelin` | CLI entrypoint exposing `version`, `manifest validate`, `probe`, `plan`, `apply`, `tui`, `boot-plan`, `stage`, `update`, `commit`, and `rollback`. |
| `pkg/manifest` | Pure schema parser and validator for `ImageManifest` (`apiVersion: myelin.axonwall.io/v1alpha1`, `kind: ImageManifest`) — branding/label prefixes (`axon` / `eluvix`), `stateDirName` (parameterizing `@var_lib_<stateDirName>`), editions, `bootloader`, `installedSizeMB`, minimum hardware, supported layouts, `lifecycle` policy, SHA-256/signed artifacts, starter packs, declarative rootfs markers, and argv-only post-extract actions. |
| `pkg/probe` | Pure-Go `/sys/block` and raw disk header inspector (GPT GUIDs, MBR types, UTF-16LE partlabels, ZFS uberblocks, LUKS2, `mdadm`, NTFS/BitLocker, live-mount/holder detection, loaded drivers/AER health) supporting `--root-sysfs` and unprivileged raw disk image files. |
| `pkg/partitioner` | Full custom partitioner compiling Guided Presets (snapshot-first `64 GiB` + `swap` + remainder `ZFS tank`), Preset + Tail Reserve carving, Dual-Boot Selective Partitions, and arbitrary Custom Partition Blueprints into a validated `StorageGraph` IR plus deterministic `sfdisk` scripts. |
| `pkg/selective` | Pure dual-boot selective-partition validator (`reuse` vs `create` ESP, protected GPT GUIDs for EFI/MSR/WinRE, protected unlabeled NTFS/BitLocker/APFS/LUKS/LVM/RAID filesystems, exact `"ERASE <sorted-partitions>"` confirmation phrase). |
| `pkg/plan` | Deterministic dry-run planner translating `(ImageManifest, InstallPlan | CloudInitSeed, []DiskDevice)` into an immutable `ExecutionPlan` JSON DAG with zero disk writes. |
| `pkg/verify` | Streaming SHA-256, Ed25519/RSA detached signature, and PE/COFF Authenticode verifier (fail-closed prior to bootloader switch or slot flip). |
| `pkg/lifecycle` | Day-2 atomic update state machine (`IDLE` -> `STAGED` -> `TRANSITIONING` -> `PENDING_COMMIT` -> `COMMITTED`), deterministic 4-tier transition classifier (`live-reload`, `kexec`, `warm-boot`, `cold-boot`), cmdline lockdown guard, and rollback/commit coordinator across all 5 Axonwall forms and EluvixOS snapshot layouts. |
| `pkg/apply` | Privileged executor consuming `StorageGraph` for all 6 layouts, `mdadm` RAID-1, OpenZFS (`zroot`/`tank`, SLOG/L2ARC/spares), LUKS2 + TPM 2.0 (`PCR 0+2+7`), random-key `cryptswap`, Axonwall Hub UKI pairing, and K3s node pairing; supports `--target-image <raw.img>` and emits `[PHASE:n/total]` + JSONL events. |
| `pkg/tui` | Interactive terminal wizard and full extent-based partition editor driving `pkg/probe` -> `pkg/partitioner` -> `pkg/plan` -> `pkg/apply` directly in-process. |

## 2. Core Contracts & Security Invariants

1. **Manifest-Driven Target Independence (`specs/001-myelin-manifest/spec.md`)**: Myelin contains zero hardcoded OS package lists, Debian preseeds, or edition-specific shell scripts. Layout aliases (`rolling` -> `ext4-root`, `btrfs` -> `btrfs-snapper`, `zbm` -> `zfs-zbm`) normalize strictly in `pkg/manifest`, and Btrfs state subvolumes parameterize via `branding.stateDirName` (`@var_lib_<stateDirName>`).
2. **Snapshot-First `StorageGraph` Full Partitioner (`specs/002-myelin-partitioner/spec.md`)**: Guided installs on disks `>= 128 GiB` default to a snapshot-capable `64 GiB` root (`zfs-zbm` `zroot` or `btrfs-snapper`) + `swap` (`min(RAM, 16 GiB)`, floor `4 GiB`) + remainder `bf01` `ZFS tank`. All presets, tail reserves, selective dual-boot plans, and custom blueprints compile to one validated `StorageGraph` IR enforcing `1 MiB` (`2048`-sector) alignment, secondary GPT reserve (`>= 34` sectors), and zero overlaps.
3. **Atomic Day-2 Updates & Transition Classifier (`specs/003-myelin-lifecycle-updates-kexec/spec.md`)**: OS updates default to verified `kexec_file_load(2)` (`kexec`), automatically escalating to `warm-boot` (TPM2 PCR policy change, bootloader/GPT change, microcode/IOMMU change, `vfio-pci`/unsafe driver, `kexec` disabled, or `consecutiveKexecCount >= maxConsecutiveKexec`) or `cold-boot` (BIOS/BMC/ME/PSP capsule, PCIe aux-power firmware reset, DRAM encryption/TPM latch, or wedged PCIe AER state). Permanent boot pointers never mutate before the post-boot health gate commits.
4. **Fail-Closed Disk Safety & Wipe Guard**: Defaults to `wipePolicy: fail-closed`. Any non-empty target disk aborts with exit code `3` unless explicitly authorized (`allow-wipe-existing`, `--force-wipe`, `selective-partitions`, or `keep-partitions`).
5. **No Secrets in Args, Logs, or Persisted Plans**: Passphrases, admin passwords, K3s join/pairing tokens, and UKI pairing bundles pass solely via `fd:<n>` or mode-`0600` `/run/myelin/*` paths, are shredded on exit, and are redacted from `ExecutionPlan` JSON and JSONL event logs.
6. **Stable Exit-Code Contract**:
   - `0` — Success (valid manifest, clean dry-run plan, completed install, or committed update).
   - `1` — Runtime / I/O / external tool execution error.
   - `2` — CLI flag, schema, partition geometry, or kexec cmdline validation error.
   - `3` — Disk-safety, wipe-guard, capacity overflow, live-mount, or protected-partition refusal.
   - `4` — Cryptographic digest, detached signature, or PE/COFF Authenticode verification failure.
   - `5` — Cold-boot power-cycle required (staged cleanly and awaiting BMC or operator power cycle).

## 3. Worked Input/Output Examples

```repospec-example
id: myelin-version
title: Myelin CLI prints static version metadata cleanly
command: ./bin/myelin
args: ["version"]
expectedExitCode: 0
expectedStdoutContains: "myelin"
```

```repospec-example
id: myelin-manifest-validate-missing-sha
title: Myelin rejects an ImageManifest artifact missing sha256 with exit code 2
command: ./bin/myelin
args: ["manifest", "validate", "testdata/invalid-missing-sha.yaml"]
expectedExitCode: 2
expectedStderrContains: "sha256"
```

```repospec-example
id: myelin-plan-refuse-nonempty-disk
title: Myelin planner refuses wiping a non-empty disk under fail-closed policy with exit code 3
command: ./bin/myelin
args: ["plan", "--manifest", "testdata/axonwall-uki.yaml", "--config", "testdata/nonempty-no-wipe.yaml", "--probe-fixture", "testdata/probe-win11-nvme.json"]
expectedExitCode: 3
expectedStderrContains: "fail-closed"
```

```repospec-example
id: myelin-boot-plan-kexec
title: Myelin boot-plan selects kexec by default for a kernel/PID1 update on zfs-zbm
command: ./bin/myelin
args: ["boot-plan", "--current", "testdata/state-zfs-zbm-0282.json", "--update", "testdata/update-0283.yaml", "--json"]
expectedExitCode: 0
expectedStdoutContains: "\"mode\": \"kexec\""
```

### Example 1: Validate an Axonwall Full-Form `ImageManifest`
**Input / Command:**
```bash
./bin/myelin manifest validate testdata/axonwall-appliance.yaml
```
**Expected Output:**
```text
OK: manifest valid (id=axonwall-appliance, edition=axonwall, stateDirName=axonwall, defaultLayout=zfs-zbm)
```
Exit code: `0`.

### Example 2: Reject Unknown CLI Flag Fail-Closed
**Input / Command:**
```bash
./bin/myelin plan --unknown-flag
```
**Expected Output (stderr):**
```text
Error: unknown flag: --unknown-flag
```
Exit code: `2`.

### Example 3: Reject Non-Empty Disk Without Explicit Wipe Authorization
**Input / Command:**
```bash
./bin/myelin plan \
  --manifest testdata/axonwall-uki.yaml \
  --config testdata/nonempty-no-wipe.yaml \
  --probe-fixture testdata/probe-win11-nvme.json
```
**Expected Output (stderr):**
```text
Refused (wipePolicy=fail-closed): target disk /dev/nvme0n1 is non-empty (Microsoft Basic Data / NTFS detected). Pass --force-wipe, set wipePolicy: allow-wipe-existing, or configure selective-partitions.
```
Exit code: `3`.

### Example 4: Classify Update Transition as `kexec` by Default
**Input / Command:**
```bash
./bin/myelin boot-plan \
  --current testdata/state-zfs-zbm-0282.json \
  --update testdata/update-0283.yaml \
  --json
```
**Expected Output (stdout excerpt):**
```json
{
  "apiVersion": "myelin.axonwall.io/v1alpha1",
  "kind": "BootTransitionPlan",
  "mode": "kexec",
  "target": "root=ZFS=zroot/ROOT/axonwall-0.28.3",
  "reasons": ["defaultKexecEligible"],
  "consecutiveKexecAfter": 2
}
```
Exit code: `0`.

## 4. Edge & Error Cases

- Running `myelin apply` without root privileges on a real block device (when `--target-image` is absent) exits `1` before touching any device.
- Target disks that are currently mounted, swap-backed, or members of an active `zpool`/`mdadm` array fail closed with exit code `3`.
- Missing, malformed, or unknown `apiVersion` / `kind` fields in `ImageManifest` or `InstallPlan` fail closed with exit code `2`.
- Any artifact failing SHA-256 digest, detached signature, or PE/COFF Authenticode check aborts with exit code `4` prior to writing ESP or slot partitions.
- Selective-partition plans missing the exact sorted `"ERASE <part1> <part2>"` confirmation string fail closed with exit code `3`.
- Unattended `cold-boot` updates without a configured BMC driver stage cleanly and exit `5` (`COLD_BOOT_REQUIRED`) rather than silently issuing a warm reboot.

## 5. Anti-Erosion & Module Boundaries

- **Pure Planning & Classification Layer (`pkg/manifest`, `pkg/probe`, `pkg/partitioner`, `pkg/selective`, `pkg/plan`, `pkg/lifecycle`)**: Zero block-device writes, zero reboot syscalls, and zero shell execution; fully unit-testable unprivileged on Linux and macOS using fixtures.
- **No Shell Interpolation (`pkg/apply`)**: All external storage and bootloader commands execute via `exec.CommandContext(ctx, bin, argv...)` with explicit argument arrays — never `sh -c`.
- **Function Cohesion (`<= 80` lines)**: Keep validators, partition geometry solvers, transition classifiers, and phase executors modular and strictly typed.
- **Zero Product Coupling**: Product branding, `labelPrefix`, `stateDirName`, package markers, and starter packs live exclusively in `ImageManifest`.
