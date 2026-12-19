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

- `ksud-e1s-S921BXXSFDZF2-v3.3.1-kdp` — the 3.3.1 no-patch-text KernelSU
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

## Entry 2 (2026-12-18): JEZK1 / KernelSU 3.2.5 (weishu)

Phone moved to S921BXXSJEZK1 (SPL 2026-11-05, One UI 9, kernel 6.1.162-android14-11) via Odin. New entry `e1s-S921BXXSJEZK1-cve-2026-98260-ksu325`:

- **Exploit**: SamTimer-lineage binary built from the SamTimer-jek1 tree + the permanent phys-scan patch (odd-slide-boot fix, see PORT-NOTES-JEK1.md) + `--package-name me.weishu.kernelsu` at both staging sites; embedded byte-exact (single occurrence) in the RMG wrapper. libtimer sha256 `e7f13611...` (A/B-verified build), wrapper sha256 `14485c22...`.
- **KernelSU**: `ksud-e1s-S921BXXSJEZK1-v3.2.5-kdp` = Time-My-Galaxy generic KSU (weishu) 6.1.162 daemon; embedded module audited vs our JEZK1 vmlinux: 202/202 undefined syms resolve, `__versions` empty (manual relocation), 0 stop_machine refs, vermagic exact `6.1.162-android14-11`. Pairs with the already-installed me.weishu.kernelsu 3.2.5 (32525) manager.
- Entry 1 (DZF2/ksu331) KEPT as a legacy entry at Krister's request: the artifacts are hardware-proven on 6.1.157-era S921B firmware and may benefit other users still on pre-November-2026 patches. Kernel-version matching (6.1.157 vs 6.1.162) prevents cross-selection; phone-side KnownGood cache hygiene is handled at the gate (disarm + fresh online run), not by deleting history.

Hardware status at publish: exploit chain hardware-proven on this exact kernel (2026-12-18 00:40 root via the same libtimer, ksunext pairing); THIS entry (weishu pairing) unverified-until-first-run.

## Entry 3 (2026-12-18): JEK1 / KernelSU 3.3.2 (the update ritual, first run)

`e1s-S921BXXSJEZK1-cve-2026-98260-ksu332`: same exploit artifact as entry 2 (manager-agnostic wrapper); new `ksud-e1s-S921BXXSJEZK1-v3.3.2-kdp` (sha `de259fd0...`) built from tiann v3.3.2 (fdd2012b, code 32767, uapi 7) + samsung-kdp-rkp-defex patch hand-rebased (4 conflict files: init.c, selinux_hide.c = kprobe routing composed with v3.3.2 LSM/backup rework; patch_memory.c NO_PATCH_TEXT guard; tp_marker.c includes) + CONFIG_KSU_SAMSUNG_NO_PATCH_TEXT=y, vermagic exact `6.1.162-android14-11`. Module audit vs JEZK1 vmlinux: 242/242 syms resolve, __versions empty, 0 stop_machine refs; embedded-module deflate match verified. Pairs with the official KernelSU 3.3.2 manager (32767-7). Entry 2 (3.2.5) demoted to legacy — a 3.3.x manager refuses a 3.2.5 module. Build tree: WSL ~/ksu332 (branch e1s/v3.3.2); upstreamed to private Krittzer/KernelSU-e1s pending.

## Entry 3 rebuild (2026-12-19): allowlist persistence + prune-safety fixes

Same payloadId and file name, new binary (sha `5f30f4d6...`, 5,543,760 bytes); manifest size/sha updated in `support/targets-v3.json`. Exploit artifact unchanged (`cve-2026-98260-app.so`, `14485c22...`).

Kernel changes on top of the 2026-12-18 build (source: KernelSU commit `0cdd7a6e` on `e1s/v3.3.2`, WSL `~/ksu332`):

- **`policy/allowlist.c`** — save-on-grant replaced. Old writer ran as task_work on PID 1, non-atomic `O_TRUNC` write, no retry, silent failure; grants then landed in the kernel but never reached `.allowlist`, so they vanished on the next reboot (root-caused on this device: kernel-truth showed apps locked while the file stayed byte-perfect). New writer: coalescing workqueue item (500 ms debounce, bursts collapse into one write), snapshot under the policy mutex, temp file + `fsync` + atomic `vfs_rename` over `.allowlist` (a crash can no longer truncate it), up to 3 retries 2 s apart, all failures logged with the `ksu_persist` tag, work cancelled at module exit.
- **`manager/throne_tracker.c`** — the grant destroyer. `track_throne` runs on every `packages.list` fsnotify event; events fire while PackageManager is still creating/filling the file, and the parser aborted the whole scan on the first torn line. Empty or truncated snapshots then pruned arbitrary grants and could de-crown the manager until the next rescan. The parser now skips malformed lines, detects an unterminated trailing line (mid-write state), and both the crown and prune paths act only on complete, non-empty snapshots.
- **`manager/pkg_observer.c`** — trailing-edge debounced rescan (system_wq, 2 s after the last `packages.list` event) so genuine uninstalls still get pruned once the file settles; cancelled at observer exit.
- **`feature/sucompat.c`** — `ksud` path lookups (faccessat/newfstatat redirect + the execve fd open) retry once on the transient root-context lookup denials this Samsung KDP/defex layer exhibits; a single flaked lookup used to silently downgrade a granted libsu app (Material Files is the canonical victim) into a non-root shell for its whole process lifetime.

Ground truth for these fixes: the "libsu 6 mystery" does not exist — libsu 6.0.0 still `exec("su")` (upstream source verified), and other libsu apps root fine through this module's sucompat path. Material Files' zero-sulog behavior was its silent ENOENT fallback to Shizuku; the sulog shows every "MF with root" moment going through the Shizuku starter. Fixed grants make the normal path work.

Verification tooling: `~/ksu332/tools/ksu-policy-dump.c` (cross-compiled, on-phone `/data/local/tmp/ksu-policy-dump`) reads the kernel-truth UID policy snapshot via `KSU_IOCTL_GET_UID_POLICY_SNAPSHOT` — check `uid=10335 allow=1` after the next restage, then after the next package-install burst (old builds lost grants there), and `dmesg | grep ksu_persist` from an init-context script for save confirmation.


## Entry 4 (2026-12-19): JEZK1 / KernelSU 3.3.2 / CVE-2026-99491 (Wacom/uhid) - second root vector

`e1s-S921BXXSJEZK1-cve-2026-99491-ksu332`: the CVE-2026-99491 (wacom HID sibling-removal UAF) chain ported to e1s/JEZK1 - the exploit family whose fix is not until the Jan-2027 ASB, i.e. the expected live vector on Dec-2026+ firmware. Hardware-proven end-to-end on 2026-12-19 (module live, su verified uid=0 u:r:ksu:s0, ksud lifecycle rc=0, SELinux restored, ROOT DONE).

- **Exploit** `cve-2026-99491-app.so` (613,808 B): 1Root-S26 lineage (jonrazta89, MIT) adapted to e1s - profile offsets from the recovered JEZK1 vmlinux, e1s struct layouts from BTF (input_dev 0x648: sw 0x1d0 / vals 0x5f8; cred 0xb0 uid+4), defex creds_FAST_hash anchor, sysctl_perf_event_paranoid+mlock adjacency. Payload embeds profile + ksu332 module + ko-syms table (242 syms), stages them under /data/local/tmp/cve99491-rmg/, consumes ksud from the RMG staging. OneSU-only feature-policy tail patched to warn-and-continue (standard me.weishu.kernelsu manager lacks feature-set-su_request; root is already live at that point).
- **KernelSU**: same artifact as entry 3 (5f30f4d6, v3.3.2-kdp).
- **Status**: contract-validated through the RMG LD_PRELOAD path on-device; per-boot RMG-driven validation pending. **Manual selection** until then - entry 3 (98260) stays the auto default; both entries match the same kernelVersions (mix-up history: 5e80e7c).
- Window note: run early in boot like all trace-event exploits here (the RMG ~95 s auto-fire works; the event window closes ~99 s).
