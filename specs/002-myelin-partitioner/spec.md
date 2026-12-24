# Spec 002: `StorageGraph` Full Partitioner, Snapshot-First Defaults & Tail ZFS `tank` Carving

## 1. Purpose & Scope

This specification defines **`pkg/partitioner`** (and its interactive TUI companion `pkg/tui/partitioner`) for **Myelin**. It provides a unified, deterministic partitioner that handles:

1. **Snapshot-First Guided Defaults**: On disks `>= 128 GiB`, guided installs default to a snapshot-capable root (`zfs-zbm` `zroot` or `btrfs-snapper`) with **`512 MiB` ESP + `64 GiB` snapshot root + `swap` (`min(hostRAM, 16 GiB)`, floor `4 GiB`) + remainder `bf01` `ZFS tank`**. On disks `< 128 GiB`, the solver scales root and swap proportionally and omits tail `tank` unless explicitly requested so `16–64 GiB` VMs fit cleanly.
2. **Explicit Tail Reserve Carving (`tailReserve`)**: Lets operators bound the OS root (on `zfs-zbm`, `btrfs-snapper`, `ab`, or opt-in `ext4-root`) and reserve a clean end-of-disk extent for a **`bf01` ZFS `tank`**, a raw OpenEBS/Ceph partition, or unallocated SSD over-provisioning.
3. **Full Custom Partition Tables (`layout: custom`)**: Supports arbitrary non-standard GPT layouts mixing `create`, `reformat`, `mount-keep`, and `preserve` actions across single, cloned-mirror, or asymmetric mixed-disk hosts.

## 2. Core Contracts & Security Invariants

### 2.1 `StorageGraph` IR Structs

| Type | Key Fields | Purpose |
| :--- | :--- | :--- |
| `StorageGraph` | `disks[]`, `raids[]`, `luks[]`, `zfsPools[]`, `btrfsSubvols[]`, `mounts[]`, `sfdiskScripts{}` | Single canonical execution plan consumed by `pkg/apply` and rendered by `pkg/tui`. |
| `DiskSpec` | `path`, `sizeMB`, `tableMode` (`gpt-new` / `gpt-preserve`), `biosBoot`, `cloneTo[]`, `partitions[]` | Per-disk partition table contract. |
| `PartitionSpec` | `number`, `label`, `typeGUID`, `action` (`create` / `reformat` / `mount-keep` / `preserve`), `startMiB`, `sizeExpr`, `resolvedStartSector`, `resolvedSectorCount`, `fsType`, `mountPoint`, `role` | Exact extent definition and lifecycle action. |
| `RaidSpec` | `name`, `level` (`raid1`), `members[]`, `fsType`, `mountPoint` | `mdadm` system mirror definitions built from symmetric cloned partitions. |
| `LuksSpec` | `name`, `source`, `tpm2`, `passphraseRef`, `headerOverheadMiB` (`32`), `ephemeralCryptSwap` | LUKS2 encryption layer with deterministic `32 MiB` header overhead and random-key `cryptswap` when `luks2: true`. |
| `ZfsPoolSpec` | `poolName`, `topology` (`single` / `mirror` / `raidz1` / `raidz2` / `raidz3`), `vdevs[]`, `slog[]`, `l2arc[]`, `spares[]`, `ashift` (`12`), `datasets[]` | OpenZFS pool contract for `zroot` or tail/extra `tank`. |
| `BtrfsSubvolSpec` | `device`, `name` (`@`, `@snapshots`, `@home`, `@var_log`, `@var_lib_rancher`, `@var_lib_<stateDirName>`), `mountPoint`, `mountOpts` | Parameterized Btrfs subvolume and Snapper layout contract using `ImageManifest.branding.stateDirName`. |

### 2.2 Geometry, Alignment & Safety Invariants

1. **1 MiB Alignment & GPT Backup Reserve**: Every newly created partition starts on a `1 MiB` (`2048` 512-byte sector) boundary. At least `1 MiB` (`>= 34` sectors) is reserved at the end of every GPT disk for the secondary GPT header.
2. **Size Expressions (`sizeExpr`)**: Supports `fixed:<N>MiB`, `percent-disk:<P>%`, `percent-free:<P>%`, and `remainder`. At most **one** `remainder` partition is permitted per disk (duplicate `remainder` fails with exit code `2`).
3. **Guided Default Swap & Encryption Rule**: Guided swap computes `min(hostRAMMiB, 16384)` with a `4096 MiB` floor (capped downward only on disks `< 128 GiB`). Whenever `encryption.luks2: true`, swap is automatically wrapped with ephemeral random-key `cryptswap` so unencrypted pages never hit disk.
4. **Explicit Extent Actions**:
   - `create`: Carve a new partition inside an unallocated gap (or on a `gpt-new` table).
   - `reformat`: Wipe and format an existing partition (subject to `pkg/selective` protected-type/label rules).
   - `mount-keep`: Mount an existing partition without formatting (such as `ESPMode: reuse` or preserved `/home`).
   - `preserve`: Leave untouched and unmounted (such as Windows OS/Recovery partitions).
5. **Tail Reserve Carving (`tailReserve`)**:
   - `mode: zfs-pool` emits GPT type `bf01` labeled `<labelPrefix>_zfs_<idx>` and wires single or multi-disk `ZfsPoolSpec` (`tank` by default, using `mirror`/`raidz1`/`raidz2`/`raidz3` across cloned or extra disks).
   - `mode: raw-partition` emits an unformatted Linux partition for OpenEBS/Ceph/custom storage.
   - `mode: unallocated` leaves the tail unpartitioned for SSD over-provisioning or future expansion.
6. **Minimum Partition & Overhead Rules**:
   - `ESP` (`c12a7328-f81f-11d2-ba4b-00a0c93ec93b`): `>= 256 MiB` (`create`) or `>= 100 MiB` (`mount-keep` / `reuse`).
   - BIOS Boot (`ef02`, `21686148-6449-6e6f-744e-656564454649`): required (`1 MiB`–`3 MiB`) whenever `biosBoot: true`.
   - Root filesystem (`/`): `>= ImageManifest.installedSizeMB + 512 MiB` for non-UKI layouts, or `>= installedSizeMB + 64 MiB` per UKI ESP slot.
   - LUKS2 devices reserve exactly `32 MiB` header overhead when calculating usable filesystem size.
7. **Multi-Disk Cloning & Asymmetric Hosts**:
   - `cloneTo` mirrors a disk's exact GPT geometry onto peer disks of equal or larger size, pairing OS/EFI/data partitions into `mdadm` RAID-1 or mirrored `zroot` and tail `bf01` partitions into a multi-disk `tank` pool.
   - Asymmetric hosts can combine small NVMe OS disks (with optional carved tail SLOG/L2ARC `bf01` partitions) and large HDD `tank` data VDEVs in a single `StorageGraph`.

## 3. Worked Input/Output Examples

```repospec-example
id: spec002-zfs-zbm-default-1t
title: Guided zfs-zbm on 1 TiB NVMe creates 512M ESP, 64G zroot, 16G swap, and remainder ZFS tank
command: ./bin/myelin
args: ["plan", "--manifest", "testdata/axonwall-appliance.yaml", "--config", "testdata/zfs-zbm-default-1t.yaml", "--probe-fixture", "testdata/probe-empty-1t.json", "--json"]
expectedExitCode: 0
expectedStdoutContains: "\"poolName\": \"tank\""
```

```repospec-example
id: spec002-btrfs-param-subvol
title: Btrfs-snapper parameterizes @var_lib_<stateDirName> from ImageManifest branding
command: ./bin/myelin
args: ["plan", "--manifest", "testdata/eluvixos-server.yaml", "--config", "testdata/btrfs-default-1t.yaml", "--probe-fixture", "testdata/probe-empty-1t.json", "--json"]
expectedExitCode: 0
expectedStdoutContains: "@var_lib_eluvixos"
```

```repospec-example
id: spec002-reject-dual-remainder
title: Reject custom partition table declaring two remainder partitions on one disk
command: ./bin/myelin
args: ["plan", "--manifest", "testdata/eluvixos-server.yaml", "--config", "testdata/custom-dual-remainder.yaml", "--probe-fixture", "testdata/probe-empty-1t.json"]
expectedExitCode: 2
expectedStderrContains: "remainder"
```

```repospec-example
id: spec002-reject-undersized-root
title: Reject custom partition table with root smaller than installedSizeMB + 512 MiB
command: ./bin/myelin
args: ["plan", "--manifest", "testdata/eluvixos-server.yaml", "--config", "testdata/custom-tiny-root.yaml", "--probe-fixture", "testdata/probe-empty-1t.json"]
expectedExitCode: 3
expectedStderrContains: "installedSizeMB"
```

### Example 1: Guided `zfs-zbm` Default on `1 TiB` NVMe (`32 GiB` RAM)
- **Input**: `zfs-zbm` with default sizing on a `1024 GiB` disk and `32 GiB` host RAM.
- **Output (`StorageGraph` JSON excerpt)**:
  - `p1`: `512 MiB` FAT32 `ZBM-EFI` (`startMiB: 1`)
  - `p2`: `64 GiB` `bf01` (`axon_zroot_1`) -> `ZfsPoolSpec{ poolName: "zroot", topology: "single" }`
  - `p3`: `16 GiB` `swap` (`min(32 GiB, 16 GiB)`)
  - `p4`: remainder `~943 GiB` `bf01` (`axon_zfs_1`) -> `ZfsPoolSpec{ poolName: "tank", topology: "single" }`
- **Exit code**: `0`.

### Example 2: Parameterized `btrfs-snapper` Across Dual `500 GiB` SSDs + Tail `ZFS tank` Mirror
- **Input**: `eluvixos` `btrfs-snapper` (`branding.stateDirName: "eluvixos"`), `64 GiB` root, `16 GiB` swap, `cloneTo: ["/dev/sdb"]`, remainder `tank` mirror.
- **Output**: Identical GPT layout on `/dev/sda` and `/dev/sdb`, Btrfs subvolumes `@`, `@snapshots`, `@home`, `@var_log`, `@var_lib_rancher`, and `@var_lib_eluvixos`, plus `tank` ZFS `mirror` across `/dev/sda4` and `/dev/sdb4`.
- **Exit code**: `0`.

### Example 3: Non-Standard Custom Layout Preserving Windows Dual-Boot
- **Input**: `layout: custom`, `tableMode: gpt-preserve`, `preserve` on `p2..p4`, `mount-keep` on existing ESP `p1`, `create` `ext4 /` in free gap (`p5`), `create` `bf01 tank` (`p6`), leaving `100 GiB` unallocated tail.
- **Output**: Validated `StorageGraph` with `p2..p4` untouched, `p1` reused without formatting or replacing `EFI/BOOT/BOOTX64.EFI`, and exact `sfdisk` commands only for `p5` and `p6`.
- **Exit code**: `0`.

### Example 4: Reject Two `remainder` Partitions on the Same Disk
- **Input**: Custom blueprint declaring `sizeExpr: "remainder"` on both `p2` and `p3` of `/dev/nvme0n1`.
- **Output (stderr)**: `Geometry error: disk /dev/nvme0n1 declares more than one 'remainder' partition (p2, p3)`
- **Exit code**: `2`.

### Example 5: Reject Undersized Custom Root
- **Input**: Custom blueprint declaring `p5` root as `1024 MiB` when `ImageManifest.installedSizeMB` is `2048`.
- **Output (stderr)**: `Capacity refusal: root partition /dev/nvme0n1p5 (1024 MiB) is smaller than required installedSizeMB + 512 MiB (2560 MiB)`
- **Exit code**: `3`.

## 4. Edge & Error Cases

- **Misaligned custom `startMiB` or sector**: Reject non-1MiB-aligned newly created partitions with exit code `2`.
- **Overlapping custom extents**: Any two partitions whose `[startSector, startSector + sectorCount)` intervals intersect abort with exit code `2`.
- **GPT backup header collision**: Any partition extending into the final `34` sectors of a disk aborts with exit code `2`.
- **Clone target smaller than primary**: If a `cloneTo` peer disk has fewer total sectors than the primary disk's last allocated sector plus `34`-sector backup GPT reserve, abort with exit code `3`.
- **Duplicate mount points or pool names**: Reject duplicate non-empty `mountPoint` entries or colliding `ZfsPoolSpec.poolName` values with exit code `2`.
- **ZFS topology cardinality mismatch**: Reject `mirror` with `< 2` vdevs, `raidz1` with `< 3` vdevs, `raidz2` with `< 4` vdevs, or `raidz3` with `< 5` vdevs (exit code `2`).

## 5. Anti-Erosion & Module Boundaries

- **Pure Geometry Solver (`pkg/partitioner`)**: Zero block-device opens, zero root requirement, zero external binary execution. All math operates on integer `int64` MiB and 512-byte sector counts.
- **Deterministic `sfdisk` Emission**: Every `DiskSpec` emits a reproducible, sorted `sfdisk --script` buffer stored inside `StorageGraph.sfdiskScripts[diskPath]` so `myelin plan` previews the exact table `myelin apply` will write.
- **Single-Responsibility Functions (`<= 80` lines)**: Separate preset compilers (`compileUKI`, `compileAB`, `compileExt4Root`, `compileBtrfsSnapper`, `compileZfsZbm`), `applyTailReserve`, `resolveSizeExprs`, `validateNoOverlap`, and `cloneDiskSpec`.
