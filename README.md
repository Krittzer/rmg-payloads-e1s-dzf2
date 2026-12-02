# rmg-payloads-e1s-dzf2

A two-entry payload feed for [Root My Galaxy Next](https://github.com/rushiranpise/Root-My-Galaxy-Next):
**CVE-2026-98260** (POSIX CPU-timer UAF, "TimerRoot") for the Galaxy S24 Exynos
(`SM-S921B`, firmware `S921BXXSFDZF2`, kernel `6.1.157-android14-11`).

## What this is

Two entries, one exploit, two KernelSU generations:

- **`e1s-S921BXXSFDZF2-cve-2026-98260-ksu`** — KernelSU **3.2.5** pairing, hardware-verified
  on this exact phone and firmware (2026-12-01, first-try root). The conservative choice.
- **`e1s-S921BXXSFDZF2-cve-2026-98260-ksu331`** — KernelSU **3.3.1** pairing. Same exploit;
  the ksud artifact is built from tiann/KernelSU `v3.3.1` (`0c0fdb96`) with the
  `KernelSU-v3.3.1-samsung-kdp-rkp-defex.patch` from
  [rushiranpise/Root-My-Galaxy-Payloads](https://github.com/rushiranpise/Root-My-Galaxy-Payloads),
  **plus `CONFIG_KSU_SAMSUNG_NO_PATCH_TEXT=y`** — live kernel text patching compiled out, the
  Exynos-2400-EL2-safe configuration (zero `stop_machine` references, same shape as the
  device-tested 3.2.5 module). Module stamped version `32680`, matching the official
  `KernelSU_v3.3.1_32680-release.apk` manager. Audited against the recovered DZF2 `vmlinux`:
  224 undefined symbols, 0 missing from the target symbol table, 0 CRC mismatches.
  Static-audit-verified; **not yet device-confirmed — first run should be watched.**

Both entries share `cve-2026-98260-app.so` — an RMG-Next timer-contract wrapper around the SamTimer
  port of CVE-2026-98260 to this exact firmware. The embedded exploit binary is
  byte-identical (sha256 `0b6f7c0a…ef62f5`) to the build hardware-verified on a
  real SM-S921B on 2026-12-01. The wrapper stages the binary plus `uhexec` and
  `ksud` into `/data/local/tmp/samtimer/`, forks the binary in `umhpipe` mode with
  `LD_PRELOAD` cleared, and polls `cleanup.ok` — mirroring SamTimer's own app-side
  staging. Constants were derived offline from the DZF2 boot image (vmlinux-to-elf
  + BTF) and cross-validated against live kallsyms over three boots.
- `ksud-e1s-S921BXXSFDZE1-kdp` — the no-patch-text KernelSU userspace daemon +
  embedded module pair for the Exynos 2400 (live text patching panics on Exynos in
  EL2; this build does none). Audited against the DZF2 vmlinux: 202 undefined
  symbols, 0 missing, 0 CRC mismatches. Pairs with the official KernelSU manager
  **v3.2.5** (`me.weishu.kernelsu`, versionCode 32525). Do **not** pair with
  KernelSU 3.3.x managers on this kernel.

## Firmware window

The exploit targets `S921BXXSFDZF2` (June 2026 SPL) offsets exactly. It dies on
any kernel that changes layout — treat the December 2026 ASB as the expected
end of life for this profile. Requires Shizuku running (RMG Next runs timer
payloads through it only).

Use only on devices you own or are explicitly authorized to test.
