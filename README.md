# rmg-payloads-e1s-dzf2

A single-entry payload feed for [Root My Galaxy Next](https://github.com/rushiranpise/Root-My-Galaxy-Next):
**CVE-2026-98260** (POSIX CPU-timer UAF, "TimerRoot") for the Galaxy S24 Exynos
(`SM-S921B`, firmware `S921BXXSFDZF2`, kernel `6.1.157-android14-11`).

## What this is

One entry, one exploit, one KernelSU generation:

- **`e1s-S921BXXSFDZF2-cve-2026-98260-ksu331`** — the **KernelSU 3.3.1** pairing.
  Same exploit as always; the ksud artifact is built from tiann/KernelSU `v3.3.1`
  (`0c0fdb96`) with the `KernelSU-v3.3.1-samsung-kdp-rkp-defex.patch` from
  [rushiranpise/Root-My-Galaxy-Payloads](https://github.com/rushiranpise/Root-My-Galaxy-Payloads),
  **plus `CONFIG_KSU_SAMSUNG_NO_PATCH_TEXT=y`** — live kernel text patching compiled
  out, the Exynos-2400-EL2-safe configuration (zero `stop_machine` references).
  Module stamped version `32680`, matching the official
  `KernelSU_v3.3.1_32680-release.apk` manager. Audited against the recovered DZF2
  `vmlinux`: 224 undefined symbols, 0 missing from the target symbol table,
  0 CRC mismatches. **Device-confirmed 2026-12-02** and in daily use since —
  roots in 11–15 s on a settled boot.

The exploit artifact `cve-2026-98260-app.so` (490,392 bytes, sha256
`d2f6964b…e9e96b`, the "v5" trim: llvm-stripped, symlink staging, fast poll)
is an RMG-Next timer-contract wrapper around the CVE-2026-98260 exploit
(originally shipped in the SamTimer app), ported to this exact firmware. The
embedded exploit binary is **code-identical** (same machine code, verified by
section diff) to the build hardware-verified on a real SM-S921B on 2026-12-01
— later revisions hardened the staging/cleanup script and stripped debug
tables, so the file bytes differ; the original unstripped build (sha256
`0b6f7c0a…ef62f5`) remains the verification reference, and each revision was
itself hardware-re-verified on this device. The wrapper stages the binary plus `uhexec` and
`ksud` into `/data/local/tmp/samtimer/`, forks the binary in `umhpipe` mode
with `LD_PRELOAD` cleared, polls `cleanup.ok` with kill-proof backstops
(module-live ground truth, marker backstop, detached mount backstop), and
short-circuits safely when root is already live. Constants were derived
offline from the DZF2 boot image (vmlinux-to-elf + BTF) and cross-validated
against live kallsyms over three boots.

- `ksud-e1s-S921BXXSFDZF2-v331-kdp` — the 3.3.1 no-patch-text KernelSU
  userspace daemon + embedded module pair for the Exynos 2400. Pairs with the
  official KernelSU manager **v3.3.1** (`me.weishu.kernelsu`, versionCode
  32680). Do **not** mix with other manager versions on this kernel.

## History note

This feed previously carried a second entry, `…-ksu` (KernelSU 3.2.5 pairing,
daemon `ksud-e1s-S921BXXSFDZE1-kdp`). It was removed in `5e80e7c`
(2026-12-09) after the two visually similar rows caused payload mix-ups in
automated runs. The 3.2.5 artifacts remain retrievable from the git history
of this repository.

## Firmware window

The exploit targets `S921BXXSFDZF2` (June 2026 SPL) offsets exactly. It dies on
any kernel that changes layout — treat the December 2026 ASB as the expected
end of life for this profile. Requires Shizuku running (RMG Next runs timer
payloads through it only).

Use only on devices you own or are explicitly authorized to test.
