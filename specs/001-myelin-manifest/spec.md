# Spec 001: `ImageManifest`, `InstallPlan` & Deterministic Dry-Run Planner

## 1. Purpose & Scope

This specification defines the foundational declarative contracts for **Myelin** (`github.com/axonwall/myelin`, `apiVersion: myelin.axonwall.io/v1alpha1`):

1. **`ImageManifest`**: Describes what is being installed (branding/label prefix, `stateDirName`, edition, `bootloader`, `installedSizeMB`, minimum hardware, supported storage layouts, `lifecycle` policy, SHA-256/signature-verified artifacts, starter packs, rootfs markers, and argv-only post-extract actions). Both **Axonwall** (`uki-compact`, `uki-dual-esp`, `ab`, `btrfs-snapper`, `zfs-zbm`) and **EluvixOS** (snapshot-first `btrfs-snapper` / `zfs-zbm`, plus opt-in `ext4-root`) ship an `ImageManifest` so Myelin stays OS-agnostic.
2. **`InstallPlan` (and Cloud-Init NoCloud `user-data` Adapter)**: Describes how a target host is provisioned — either via a snapshot-first preset layout (defaulting to `64 GiB` snapshot root + `swap` + remainder `ZFS tank` on disks `>= 128 GiB`) or via `layout: custom` with an explicit `partitionTable` (`DiskSpec[]`) blueprint.
3. **Deterministic Dry-Run Planner (`myelin plan`)**: Compiles `(ImageManifest, InstallPlan, []DiskDevice)` into a pure, reproducible `ExecutionPlan` JSON DAG embedding the validated `StorageGraph` with zero side effects on disk.

## 2. Core Contracts & Security Invariants

### 2.1 `ImageManifest` Schema (`apiVersion: myelin.axonwall.io/v1alpha1`, `kind: ImageManifest`)

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `apiVersion` | `string` | Yes | Must equal `"myelin.axonwall.io/v1alpha1"`. |
| `kind` | `string` | Yes | Must equal `"ImageManifest"`. |
| `metadata.id` | `string` | Yes | DNS-label identifier (e.g. `axonwall-appliance`, `eluvixos-server`). |
| `metadata.version` | `string` | Yes | SemVer string (e.g. `0.28.2`). |
| `branding.product` | `string` | Yes | Display name (e.g. `Axonwall`, `EluvixOS`). |
| `branding.labelPrefix` | `string` | Yes | Partition/FS label prefix (`axon` or `eluvix`), validated `^[a-z][a-z0-9]{1,7}$`. |
| `branding.stateDirName` | `string` | Yes | Persistent state directory & Btrfs subvolume suffix (`axonwall` or `eluvixos`), validated `^[a-z][a-z0-9_-]{1,31}$`. Drives `@var_lib_<stateDirName>` -> `/var/lib/<stateDirName>`. |
| `branding.espSubdir` | `string` | Yes | Relative ESP directory (e.g. `EFI/axonwall` or `EFI/eluvixos`), no `..` traversal. |
| `edition` | `string` | Yes | One of `edge-uki`, `eluvixos`, `axonwall`, `minimal`, `vault`, `beaver`, `k3s-storage`. |
| `osFamily` | `string` | Yes | One of `uki`, `debian`, `alpine`. |
| `bootloader` | `string` | Yes | One of `direct-uki-esp`, `grub-efi-bios`, `grub-btrfs`, `zfsbootmenu-uki`. |
| `installedSizeMB` | `int` | Yes | Unpacked rootfs footprint in MiB (`>= 64`); partitioner enforces root fit `>= installedSizeMB + 512 MiB` (non-UKI) or `>= installedSizeMB + 64 MiB` (UKI ESP). |
| `minHardware` | `object` | Yes | `{ diskMB: int, ramMB: int, requireUEFI: bool }`. |
| `supportedLayouts` | `[]string` | Yes | Non-empty subset of `uki-dual-esp`, `uki-compact`, `ab`, `ext4-root`, `btrfs-snapper`, `zfs-zbm`. |
| `defaultLayout` | `string` | Yes | Must be a member of `supportedLayouts`. Guided appliance manifests default to snapshot-capable `zfs-zbm` or `btrfs-snapper` (`uki-dual-esp` for `edge-uki`). |
| `lifecycle` | `object` | No | Day-2 update defaults: `{ healthTimeoutSec: 180, maxConsecutiveKexec: 5, keepSnapshots: 10, kexecUnsafeDrivers: []string }`. |
| `artifacts` | `[]Artifact` | Yes | Non-empty list: `{ id, role, format, uri, sha256, signatureUri?, requirePeSignature? }`. `sha256` must be exactly 64 lowercase hex chars. |
| `starterPacks` | `[]StarterPack` | No | Optional first-boot packs: `{ id, name, description }`. |
| `markers` | `map[string]string` | No | Declarative rootfs marker files written on target (relative paths under `/etc/`, no `..`). |
| `postExtract` | `[]ExecAction` | No | Argv-only post-extract commands: `{ bin, args, chroot: bool }` — shell wrappers (`sh -c`, `bash -c`) are rejected. |

### 2.2 `InstallPlan` Schema (`apiVersion: myelin.axonwall.io/v1alpha1`, `kind: InstallPlan`)

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `apiVersion` | `string` | Yes | Must equal `"myelin.axonwall.io/v1alpha1"`. |
| `kind` | `string` | Yes | Must equal `"InstallPlan"`. |
| `edition` | `string` | Yes | Must match `ImageManifest.edition`. |
| `layout` | `string` | Yes | Member of `ImageManifest.supportedLayouts`, legacy alias (`rolling` -> `ext4-root`, `btrfs` -> `btrfs-snapper`, `zbm` -> `zfs-zbm`), or `"custom"` when `partitionTable` is supplied. |
| `wipePolicy` | `string` | Yes | One of `fail-closed` (default), `allow-wipe-existing`, `selective-partitions`, `keep-partitions`. |
| `disks` | `object` | Yes | `{ system: []string, zfsExtra?: []string, zfsSlog?: []string, zfsL2arc?: []string, zfsSpare?: []string, zfsTopology?: string, zfsAllocMode?: string, customZfsGB?: int, slotMB?: int, rootGB?: int, swapGB?: int, logsGB?: int }`. |
| `tailReserve` | `object` | No | Optional end-of-disk reservation on preset layouts (defaults to `{ mode: "zfs-pool", poolName: "tank", sizeSpec: "remainder" }` on disks `>= 128 GiB`). |
| `partitionTable` | `[]DiskSpec` | Cond. | Required when `layout == "custom"`: explicit per-disk partition extents defined in `specs/002-myelin-partitioner/spec.md`. |
| `selective` | `object` | Cond. | Required when `wipePolicy == "selective-partitions"`: `{ disk, espMode: "reuse"|"create", espPartition, targets: [{role, path}], allowUnlabeled?: bool, confirmationPhrase: string }`. |
| `encryption` | `object` | No | `{ luks2: bool, tpm2: bool, passphraseRef?: "fd:<n>" | "/run/myelin/..." }`. When `luks2: true`, swap automatically wraps with ephemeral random-key `cryptswap`. |
| `identity` | `object` | No | `{ hostname, adminUser, adminPasswordRef?: "fd:<n>" | "/run/myelin/..." }`. |
| `ukiHub` | `object` | No | `{ server, pairBundleRef?: "/run/myelin/...", expectedSha256?: string }`. |
| `k3s` | `object` | No | `{ role: "server"|"agent", serverUrl?, pairServer?, pairTlsSha256?, pairCodeRef?: "/run/myelin/...", zfsArcMaxMB?: int }`. |
| `starterPacks` | `[]string` | No | Subset of `ImageManifest.starterPacks[].id`. |

### 2.3 Cloud-Init NoCloud `user-data` Alias Mapping

`pkg/manifest` normalizes legacy `axonwall-install` Cloud-Init keys into `InstallPlan`:
- `install_mode`: `rolling`/`single` -> `ext4-root`, `btrfs`/`btrfs-snapper`/`snapper` -> `btrfs-snapper`, `zbm`/`zfsbootmenu` -> `zfs-zbm`, `ab`/`dual-root` -> `ab`, `uki-dual-esp`/`dual-esp` -> `uki-dual-esp`, `uki-compact`/`compact-esp` -> `uki-compact`.
- `target_disk` / `system_raid_disks` -> `disks.system`.
- `allow_wipe_existing: true` -> `wipePolicy: allow-wipe-existing` (absence ALWAYS keeps `fail-closed`).
- `slot_size_gb` -> `disks.slotMB` (`slot_size_gb * 1024`).
- `zfs_alloc_mode` / `zfs_size_gb` -> `tailReserve` / `disks.zfsAllocMode` / `disks.customZfsGB`.

### 2.4 Exit-Code Contract

| Code | Meaning | Triggered By |
| :--- | :--- | :--- |
| `0` | Success | Valid manifest, deterministic plan emitted, apply completed, or update committed. |
| `1` | Runtime / I/O error | Missing root privileges on real device, disk I/O failure, or external tool failure. |
| `2` | CLI / schema validation error | Unknown flag, invalid YAML/JSON, missing `sha256`, invalid `stateDirName`, invalid layout/edition, or shell wrapper in `postExtract`. |
| `3` | Disk-safety / wipe-guard refusal | Non-empty disk under `fail-closed`, mounted/busy disk, protected GPT GUID/FS in `selective-partitions`, capacity overflow, or missing confirmation phrase. |
| `4` | Cryptographic verification failure | Artifact SHA-256 mismatch, invalid detached signature, or invalid/missing PE/COFF Authenticode signature. |
| `5` | Cold-boot power-cycle required | Staged cleanly; awaiting BMC or operator power cycle to drop PCIe/system rails. |

## 3. Worked Input/Output Examples

```repospec-example
id: spec001-validate-axonwall-uki
title: Validate Axonwall Zero-Shell Edge UKI ImageManifest
command: ./bin/myelin
args: ["manifest", "validate", "testdata/axonwall-uki.yaml"]
expectedExitCode: 0
expectedStdoutContains: "edition=edge-uki"
```

```repospec-example
id: spec001-reject-missing-sha256
title: Reject ImageManifest artifact without 64-hex sha256
command: ./bin/myelin
args: ["manifest", "validate", "testdata/invalid-missing-sha.yaml"]
expectedExitCode: 2
expectedStderrContains: "sha256"
```

```repospec-example
id: spec001-plan-axonwall-zfs-zbm
title: Emit deterministic ExecutionPlan JSON for Axonwall zfs-zbm enterprise mirror layout
command: ./bin/myelin
args: ["plan", "--manifest", "testdata/axonwall-appliance.yaml", "--config", "testdata/axonwall-zfs-zbm-mirror.yaml", "--probe-fixture", "testdata/probe-empty-2x500g.json", "--json"]
expectedExitCode: 0
expectedStdoutContains: "\"layout\": \"zfs-zbm\""
```

```repospec-example
id: spec001-refuse-selective-ntfs
title: Refuse selective-partition install targeting unlabeled NTFS partition
command: ./bin/myelin
args: ["plan", "--manifest", "testdata/eluvixos-server.yaml", "--config", "testdata/selective-ntfs-unlabeled.yaml", "--probe-fixture", "testdata/probe-win11-nvme.json"]
expectedExitCode: 3
expectedStderrContains: "ntfs"
```

### Example 1: Valid Axonwall Edge UKI `uki-dual-esp` Plan
- **Input**: `myelin plan --manifest testdata/axonwall-uki.yaml --config testdata/uki-dual-esp.yaml --probe-fixture testdata/probe-empty-16g.json --json`
- **Output (stdout)**: Deterministic JSON `ExecutionPlan` with `edition: "edge-uki"`, `layout: "uki-dual-esp"`, `bootloader: "direct-uki-esp"`, `dryRun: true`, two FAT32 ESP partitions (`ESP-A`, `ESP-B`), and a `cidata` partition.
- **Exit code**: `0`.

### Example 2: Valid Axonwall `zfs-zbm` Default Snapshot Layout (`64 GiB` `zroot` + `swap` + Tail `tank`)
- **Input**: `myelin plan --manifest testdata/axonwall-appliance.yaml --config testdata/axonwall-zfs-zbm-mirror.yaml --probe-fixture testdata/probe-empty-2x500g.json --json`
- **Output (stdout)**: Deterministic JSON `ExecutionPlan` creating mirrored `64 GiB` `zroot` pool, mirrored `swap`, and remainder mirrored `tank` pool with `zfsbootmenu-uki` ESPs and `secretsRedacted: true`.
- **Exit code**: `0`.

### Example 3: Valid EluvixOS `btrfs-snapper` Parameterized State Subvolume
- **Input**: `myelin plan --manifest testdata/eluvixos-server.yaml --config testdata/btrfs-default-1t.yaml --probe-fixture testdata/probe-empty-1t.json --json`
- **Output (stdout)**: Deterministic JSON `ExecutionPlan` containing subvolume `@var_lib_eluvixos` mounted at `/var/lib/eluvixos`, `64 GiB` Btrfs root, `swap`, and remainder `bf01` `tank`.
- **Exit code**: `0`.

### Example 4: Selective-Partition Refusal on Unlabeled NTFS Partition
- **Input**: `myelin plan --manifest testdata/eluvixos-server.yaml --config testdata/selective-ntfs-unlabeled.yaml --probe-fixture testdata/probe-win11-nvme.json`
- **Output (stderr)**: `Refused (selective-partitions): target /dev/nvme0n1p3 has protected filesystem "ntfs" without matching label`
- **Exit code**: `3`.

### Example 5: Reject Missing Artifact SHA-256
- **Input**: `myelin manifest validate testdata/invalid-missing-sha.yaml`
- **Output (stderr)**: `Validation error: artifacts[0].sha256 must be a 64-character lowercase hexadecimal digest`
- **Exit code**: `2`.

## 4. Edge & Error Cases

- **Missing or invalid `apiVersion` / `kind`**: Reject immediately with exit code `2`.
- **Invalid `branding.stateDirName`**: Reject values failing `^[a-z][a-z0-9_-]{1,31}$` (preventing path traversal or malformed Btrfs subvolume names) with exit code `2`.
- **Edition or bootloader mismatch**: Reject when `InstallPlan.edition` differs from `ImageManifest.edition` or `layout` is absent from `ImageManifest.supportedLayouts` (exit code `2`).
- **Path traversal**: Reject any `branding.espSubdir`, `markers` key, or `postExtract` relative path containing `..` (exit code `2`).
- **Shell execution in `postExtract`**: Reject `bin` equal to `sh`, `/bin/sh`, `bash`, `/bin/bash`, or `dash` with exit code `2`.
- **Plaintext secrets in `InstallPlan`**: Reject inline `passphrase`, `adminPassword`, `joinToken`, or `pairCode` fields — only `fd:<n>` or `/run/myelin/*` `*Ref` fields are accepted (exit code `2`).
- **Signature required without signature**: When `requirePeSignature: true` and the `.efi` lacks a valid PE/COFF Authenticode signature (or `.efi.sig` fails), abort with exit code `4`.

## 5. Anti-Erosion & Module Boundaries

- **Pure Schemas & Planner (`pkg/manifest`, `pkg/probe`, `pkg/partitioner`, `pkg/selective`, `pkg/plan`, `pkg/lifecycle`)**: Strictly side-effect-free; zero writes and zero external binaries during `manifest validate`, `plan`, or `boot-plan`.
- **Single-Responsibility Helpers (`<= 80` lines)**: Keep schema validation, layout alias normalization, Cloud-Init mapping, and selective-partition rule checks decomposed into cohesive functions.
- **Deterministic Serialization**: Sort disks, partitions, and selective confirmation targets lexicographically so identical inputs always yield byte-identical JSON.
- **Secret Redaction Guarantee**: `ExecutionPlan` structs never embed raw credential strings; only redacted booleans and safe reference kinds (`fd` / `run-file`) appear in serialized output.
