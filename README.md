# rmg-payloads-e1s-dzf2

A one-entry payload feed for [Root My Galaxy Next](https://github.com/rushiranpise/Root-My-Galaxy-Next):
**CVE-2026-98260** (POSIX CPU-timer UAF, "TimerRoot") for the Galaxy S24 Exynos
(`SM-S921B`, firmware `S921BXXSFDZF2`, kernel `6.1.157-android14-11`).

## What this is

- `cve-2026-98260-app.so` — an RMG-Next timer-contract wrapper around the SamTimer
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
