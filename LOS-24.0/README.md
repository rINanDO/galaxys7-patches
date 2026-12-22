# LineageOS 24.0/Android 17 patches for Galaxy S7 (HeroLTE) support

These instructions assume that:

- the LineageOS 24.0 sources live (or will live) in `~/android/system`
  (see <https://github.com/LineageOS/android/tree/lineage-24.0>)
- this repository is cloned in `~/android/system/patches/galaxys7-patches`
- `git`, `git-lfs`, `repo` and `xmllint` are installed, plus the usual
  LineageOS build dependencies

All scripts accept the source root as their last argument and default to the
current directory. Run them directly (`./setup.sh`); sourcing them
(`. setup.sh`) also works.

## Quick start: set up everything

```bash
cd ~/android/system
patches/galaxys7-patches/LOS-24.0/setup.sh
```

`setup.sh` does the whole job and can be re-run at any time:

1. `repo init -b lineage-24.0 --git-lfs` if the directory isn't a checkout yet
2. `cleanup.sh`: removes local manifests of other devices and drops any
   previously applied patches (herolte's or another device's)
3. installs `herolte-24.0.xml` into `.repo/local_manifests/`
4. `repo sync -d --force-sync`
5. `apply.sh`
6. with `--gcc13`: `features/gcc13-experimental/apply.sh`

Options: `-y` (don't ask for confirmation), `--force` (see
[Cleaning up](#cleaning-up)), `-j N` (parallel sync jobs), `--gcc13` (also
apply the experimental GCC 13 kernel patches).

## Build the ROM

```bash
cd ~/android/system
. build/envsetup.sh
brunch herolte
```

Your build will be put (after many hours) in:

`~/android/system/out/target/product/herolte`

## Publishing a build as an OTA update

The Updater app in Settings → System → System updates reads its list of
builds from `ota/herolte.json` in this repository (the
`updater_server_url` overlay in `device/samsung/herolte`). It offers a
build when its `type` matches the installed one (`UNOFFICIAL`) and its
`datetime` is newer than the installed build's `ro.build.date.utc`. It
downloads the zip and reboots into recovery, which installs it.

To publish a build, add its changelog entry to this README first, then:

```bash
patches/galaxys7-patches/LOS-24.0/ota/publish-ota.py \
    out/target/product/herolte/lineage-24.0-<date>-UNOFFICIAL-herolte.zip
```

The script creates the GitHub release `lineage-24.0-<date>` and uploads
the zip. The release notes list the changelog entries of all builds
since the previous release, grouped by topic (the text before the first
colon of each entry, like `Kernel`), followed by an install note and the
zip's sha256. A file `ota/notes/<date>.md` replaces the list for that
release; the first release uses one to summarize the whole port. The
script then adds the build to `ota/herolte.json` and commits and pushes
that file. A second build of the same day replaces the zip in its
release. It refuses a zip whose build date doesn't match its name: the
older zip names in `out/` are hard links to the newest build.
`--dry-run` shows what it would do. It takes the GitHub token from git's
credential store.

Notes:

- Builds before the first release still ask an old LineageOS 21.0 OTA
  server. The first release has to be installed by hand in TWRP.
- `bootable_recovery` 0003 makes uncrypt also write the recovery
  arguments to `/cache/recovery/command`, so a TWRP that doesn't read the
  misc partition still installs the downloaded update.

## Cleaning up

To return the tree to plain LineageOS 24.0, without any local manifest or
patches:

```bash
cd ~/android/system
patches/galaxys7-patches/LOS-24.0/cleanup.sh
```

This works on the whole tree, whichever device it was set up for. It lists
what it is going to do and asks before doing it:

- local manifests are moved to `.repo/local_manifests.backup/<date>/`
- unfinished `git am`/rebase/cherry-pick operations are aborted
- local commits (applied patches) are dropped and every project is synced to
  its manifest revision; add `--fetch` to also fetch updates from the network

It refuses to continue when a project has uncommitted changes, or when a
device repo has commits that aren't pushed to any remote. Commit/push or stash
that work first, or pass `--force` to throw it away.

## Applying or reverting only the patches

When the local manifest is already installed and synced:

```bash
cd ~/android/system
patches/galaxys7-patches/LOS-24.0/apply.sh
patches/galaxys7-patches/LOS-24.0/revert.sh
```

A repo whose patches don't apply is left in the middle of `git am` so it can
be resolved by hand; the output points at a log with the details. `revert.sh`
aborts that and resets the patched repos with `repo sync`.

## Optional, experimental: build the kernel with host GCC 13

See [features/gcc13-experimental/README.md](features/gcc13-experimental/README.md)
for the requirements. Apply the LOS-24.0 patches first (or use
`setup.sh --gcc13`):

```bash
cd ~/android/system
patches/galaxys7-patches/LOS-24.0/features/gcc13-experimental/apply.sh
patches/galaxys7-patches/LOS-24.0/features/gcc13-experimental/revert.sh
```

## Maintaining the patch set

- The patched repositories are listed once, in `common.sh` (`PATCHED_REPOS`).
  To track a new repo, add a line there and put its `git format-patch` output
  in the matching directory. A feature's repositories are listed in its own
  `apply.sh`/`revert.sh`.
- Device, kernel, hardware and vendor repos are forks, listed in
  `herolte-24.0.xml`. `create-lineage-24.0-branches.sh` creates and pushes
  the `lineage-24.0` branch in each `rinando/` repo.

## What these patches address

HeroLTE (Galaxy S7, exynos8890) is, like the Tab S2 (gts210wifi,
exynos5433), a "legacy" device: an old, no-longer-updated 3.x/4.x kernel,
partial (or no) Treble, and closed-source vendor blobs that were never
built against anything newer than Android 9-10. A straight `repo sync` to
LineageOS 24.0 builds against current AOSP, which has spent several
releases actively removing exactly the compatibility shims these devices
still depend on. The patches below restore or re-add what's needed,
grouped by the underlying problem rather than by which repo they happen to
live in:

- **No-BPF kernel support** (`system_bpf`, `system_netd`,
  `packages_modules_Connectivity`, `packages_modules_DnsResolver`): modern
  Android assumes the kernel supports eBPF for network stats, traffic
  policing, and the no-longer-optional netd/NetBpfLoader stack. This
  device's kernel predates BPF entirely, so these teach the loader,
  netd, DnsResolver and the Connectivity module to degrade gracefully
  (skip BPF-backed stats, don't abort on missing cgroup v2/BPF
  directories) instead of crashing or failing to boot. This is the same
  class of fix gts210wifi needed, and was reused directly here since it's
  the identical upstream `system/bpf` et al. code.
- **Background network restrictions and traffic stats without BPF**
  (`system_netd` 0004, `packages_modules_Connectivity` 0014,
  `packages_modules_DnsResolver` 0002, and the `universal8890-common`
  device tree): Doze, App Standby, Android 16's background restriction and
  LineageOS's per-app network switch are BPF firewall chains, which did
  nothing on this kernel, so apps kept their network with the screen off
  and in the background. netd builds them as iptables chains again, as on
  Android 12 (`fw_dozable`, `fw_standby`, `fw_background`,
  `fw_restricted`, ..., each with an `_in` chain for incoming packets).
  Without BPF, Connectivity keeps its configuration, UID owner and data
  saver maps in memory, so blocked reasons, the blocked status apps are
  told and closing the sockets of a blocked app (the kernel's
  `SOCK_DESTROY`) work as with BPF, and it sends every firewall change on
  to netd. The owner match comes from the kernel's `xt_qtaguid`; as with
  BPF, incoming packets are only dropped when they belong to a socket of a
  blocked app. The DNS resolver refuses the lookups of a blocked app at
  once, through a new `is_uid_blocked` callback into netd's firewall.
  Traffic is counted per app and per interface by `xt_qtaguid` again, as
  up to Android 9, so Settings shows data usage: netd adds the
  `-m owner --socket-exists` tracking rules (the BPF accounting rules
  used `xt_bpf` and failed to load), and Connectivity reads
  `/proc/net/xt_qtaguid/stats` and `iface_stat_fmt`, also for
  `TrafficStats`, with foreground traffic in its own counter set.
  `init.samsungexynos8890.rc` gives the qtaguid files the groups qtaguid
  checks (`net_bw_stats`, `net_bw_acct`), and system_server may write the
  `ctrl` file.
- **cgroup v1-only kernel** (`system_core`, `frameworks_base`,
  `system_zygote`): the kernel predates cgroup v2 (`libprocessgroup`'s
  default since recent AOSP), so these revert the v2-only switch and make
  cgroup/process-group creation failures non-fatal instead of refusing to
  boot. `system_zygote` does the same for Android 17's Rust `zygote_next`
  and also skips capabilities newer than the kernel (`PR_CAPBSET_READ`
  returns EINVAL past `CAP_AUDIT_READ` on 3.18) when dropping the bounding
  set, like the Java zygote. Without it every native-only sandboxed process
  (Chrome/WebView) aborts: Chrome can't load pages and all app launches stall
  for about 90 s while system_server retries. It also logs Rust panics to
  logcat, since `zygote_next`'s stderr goes to /dev/null.
- **Wi-Fi driver hangs** (`packages_modules_Wifi`): bcmdhd reports a
  firmware crash, a command timeout or a lost PCIe link as a disconnect
  with a reason code of 0x8000 or above. The Samsung Wi-Fi HAL is too old
  to turn that into a subsystem restart, so Wi-Fi stayed down until it was
  toggled by hand. The framework now restarts Wi-Fi itself on such a
  reason, at most twice an hour. The kernel also builds the driver's
  scheduled scan (`WL_SCHED_SCAN`), which Android needs for PNO, the scan
  that finds known networks while the screen is off.
- **Leftover app zygotes** (`system_core` 0007): without cgroup v2,
  `killProcessGroup()` only signals the process group. App zygotes, the
  helper processes that apps such as Netflix use, stay in the zygote's
  group, so each one was left behind until the next reboot when its app
  closed. They are now signalled directly.
- **Settings started at every battery percent** (`frameworks_base` 0007):
  the battery level broadcast started the Settings process each time,
  which ignores it unless the battery is charged.
- **Pre-5.11 kernel syscalls** (`bionic`, `art`, `external_perfetto`,
  `frameworks_native`): `memfd_create()` version checks, `epoll_pwait2`
  (added in Linux 5.11, returns `ENOSYS` on this kernel and breaks
  `BLASTBufferQueue` buffer release otherwise), and `MADV_WIPEONFORK` are
  all assumed present by current AOSP; this kernel predates all of them.
- **No/partial Treble** (`system_linkerconfig`, `vendor/lineage`): recent
  AOSP made Treble mandatory and removed the legacy linker-namespace
  config path entirely (`PRODUCT_FULL_TREBLE` is now an obsolete,
  ignored variable - see `build/make/core/main.mk`). `system_linkerconfig`
  restores the pre-Treble linker configuration generator that this device
  still needs; `vendor/lineage`'s generator fix keeps the device
  build config from being silently dropped by newer
  `lineage_generator`/Soong defaults.
- **Legacy (non-Treble) HIDL HALs** (`hardware_lineage_interfaces`,
  `hardware_libhardware_legacy`, `hardware_interfaces`): wifi, GNSS,
  health and power on this device are all pre-Treble legacy
  passthrough HIDL HALs that AOSP has since "sunset" (removed) in favor
  of AIDL/newer HIDL versions this hardware was never built to speak.
  These revert those removals/HAL version bumps and fix build breaks in
  the legacy HAL glue (including HeroLTE-specific fixes: a
  `universal8890-common` `wifi_hal.h` patch and a linker-error fix for
  the legacy `/vendor/bin/hw/rild`).
- **Build-system/compiler strictness** (`build_make`, `build_soong`,
  `bootable_recovery`, `system/vold`, `prebuilts_build-tools`): newer
  Clang/Kati/Soong reject things older vendor code and prebuilts relied
  on - a stricter `link_type_error` is downgraded back to a warning,
  missing `<vector>`/`<algorithm>` standard-library includes are added
  where modern headers no longer pull them in transitively, and an older
  `xz` version is restored because the current one broke this device's
  kernel build.
- **Misc stability/compat fixes** (`hardware_lineage_compat`,
  `system_memory_lmkd`, `system_security`, `frameworks_base`,
  `frameworks_native`): a null-pointer crash in the legacy `libsensor`
  compat shim, `lmkd` parsing assumptions that don't hold on this
  kernel's `/proc` layout, a keystore compatibility fix, GPU service
  disabled outright (this device's GPU driver stack predates
  `gpuservice`/BPF-backed GPU memory accounting), and SurfaceFlinger's
  HWC backpressure handling made runtime-toggleable instead of assumed.

- **No PSI, cgroup v1 only** (`system_memory_lmkd`, `system_core`): AOSP
  now requires PSI (Linux 4.20+) in `lmkd`, but this 3.18 kernel has
  neither PSI nor the in-kernel lowmemorykiller, so `lmkd` exits at once
  and `system_server` deadlocks waiting for it ("Process system isn't
  responding"). `system_memory_lmkd` reverts `lmkd: Require PSI, remove
  support for vmpressure` so `lmkd` falls back to memcg vmpressure.
  It also reverts `Remove pidfd_supported check`, because 3.18 has no
  `pidfd_open` and every process registration failed, and stops
  requiring `RssAnon` (Linux 4.5+) in `/proc/<pid>/status`, which made
  `lmkd` skip every kill candidate. Without PSI, vmpressure events keep
  coming hundreds of times a second while memory is low, so once nothing
  is left to kill, `lmkd` backs off (50 ms, doubling up to 500 ms) instead
  of retrying on every event.
  `system_core` also retries the cpuset cgroup mount without
  `cpuset_v2_mode` (Linux 4.17+), which this kernel rejects.
- **ION** (`system_sepolicy`): the camera, gralloc, hwcomposer and codec
  blobs still allocate their buffers through `/dev/ion`. AOSP removed all
  ION sepolicy, which leaves `/dev/ion` with the generic `device` label so
  every ION user is denied once SELinux is enforcing. `system_sepolicy`
  reverts `Remove ION sepolicy`. The camera also needs the real `libion`
  implementation, which the device tree enables with
  `$(call soong_config_set_bool,libion,legacy_impl,true)`, next to
  `$(call soong_config_set_bool,libui,legacy_gralloc,true)` for the
  gralloc 2.x mapper.
- **GCC 4.9 kernel toolchain** (`vendor_lineage`, `herolte-24.0.xml`):
  LineageOS 24.0 dropped the prebuilt GCC 4.9 toolchains from its
  manifest and removed GCC support from its kernel build
  (`kernel: Rip out GCC support`). This Linux 3.18 kernel predates
  clang-built-linux support and is built with GCC 4.9, the same
  compiler as in LineageOS 23.x. `herolte-24.0.xml` syncs
  `LineageOS/android_prebuilts_gcc_linux-x86_aarch64_aarch64-linux-android-4.9`
  and `..._arm_arm-linux-androideabi-4.9` (branch `lineage-19.1`; the arm
  one builds the 32-bit compat vDSO), and `vendor_lineage` reverts the
  GCC removal. Building the kernel with the host's GCC 13 instead is
  kept separately in `features/gcc13-experimental`.

**Explicitly not needed:** unlike gts210wifi, HeroLTE does not use the
legacy Camera HAL v1 and does not carry (or need) any of the Camera
HALv1/`camera2.legacy` restoration patches that gts210wifi's
`frameworks_av`/`frameworks_base` patch sets are mostly made of - only
HeroLTE's own small, unrelated `frameworks_av` patch (a custom
`CameraParameter` loader) applies here.

Have fun!

These patches were last tested on:
6 dec 2026.

## Changelog

The changes and fixes in each build, newest first. Each build is named
after its zip, `lineage-24.0-<date>-UNOFFICIAL-herolte.zip`.

### 20261222 (22 December 2026)

- System: fixed a freeze that could happen after a day or two of use,
  often while charging or in a pocket: the phone stopped responding, got
  hot and drained its battery until it was restarted by hand. If the
  kernel does get stuck in a similar way, the phone now restarts by
  itself after 5 seconds.
- Memory: apps such as Netflix no longer leave helper processes behind
  when they close. Each one stayed in memory until the next restart.
- Battery: Settings is no longer started at every battery percent.
- Wi-Fi: Wi-Fi recovers by itself within seconds when the Wi-Fi chip's
  firmware crashes or stops responding. Before, Wi-Fi stayed disconnected,
  and the phone couldn't sleep, until Wi-Fi was turned off and on.
- Wi-Fi: with the screen off, the phone reconnects to a known network
  after any disconnect, for example after a router restart. Before, it
  stayed off Wi-Fi until the screen was turned on.
- Sources: synced to the LineageOS 24.0 tree of 21 December 2026.

### 20261206 (6 December 2026)

- Network: Settings shows how much mobile data and Wi-Fi each app uses,
  counted by the kernel's `xt_qtaguid` instead of BPF.
- Network: turning off an app's background data, Data Saver, Doze and
  app standby now cut apps off from the network, so apps no longer keep
  syncing over Wi-Fi while the phone is idle, which drained the battery.
- Network: DNS lookups of apps that are blocked fail right away instead
  of waiting for a timeout.
- Memory: under heavy memory pressure, the low-memory killer backs off
  once no background app is left to kill, instead of retrying hundreds of
  times a second and using CPU while the phone is already short on memory.
- Calls: the other caller no longer hears an echo at high in-call volume;
  the earpiece is a little less loud, so the echo canceller can keep up.

### 20261205 (5 December 2026)

- First release, with OTA updates: Settings → System → System updates
  finds new builds in this repository's GitHub releases, and "Recent
  changes" and "View downloads" open those releases. Install this build
  by hand in TWRP once; later builds install from the Updater.
- Sources: synced to the LineageOS 24.0 tree of 5 December 2026.
