# Myelin Engineering Constitution

1. **Pure Go (`CGO_ENABLED=0`)**: Compile statically with zero CGO dependencies and zero embedded shell scripting.
2. **Manifest-Driven Independence**: Product branding, `labelPrefix`, `stateDirName`, package markers, and starter packs live exclusively in `ImageManifest`.
3. **Fail-Closed Safety & Cryptography**: Default `wipePolicy` is `fail-closed` (exit `3`); protected dual-boot GUIDs/filesystems are never erased; missing/invalid SHA-256, detached, or PE/COFF Authenticode signatures abort with exit `4`.
4. **No Shell Interpolation**: Privileged storage and bootloader commands execute strictly via `exec.CommandContext(ctx, bin, argv...)`.
5. **No Secrets in Args, Logs, or Plans**: Credentials pass via `fd:<n>` or mode-`0600` `/run/myelin/*` references only and are redacted from serialized plans.
6. **Cohesive Modularity**: Target `<= 80` lines per function; keep pure planning/classification packages side-effect-free and unprivileged-testable.
