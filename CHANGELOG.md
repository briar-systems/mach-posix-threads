# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2026-12-22

### Changed

- **Breaking:** the std dependency moves to `^11.0.0`, so a project that also depends on std moves with it. Building needs mach 8.23.0 or later.

## [0.2.1] - 2026-12-12

### Changed
- std is pinned to the release v10.10.0 (`^10.10.0`), which carries the commit 0.2.0 pinned from main.

## [0.2.0] - 2026-12-12

### Added
- `std_thread_backend_arm`, the fourth backend symbol of std main. A thread the host created runs the routine `std.sync.thread.arm_exit` gives it as it ends, through a pthread key destructor, so std's heap gives that thread's spans back (#17).

### Changed
- std is pinned to the main commit that adds the symbol, briar-systems/mach-std#1233.

## [0.1.1] - 2026-12-11

### Changed
- Builds with mach `^8` and std `^10.9.0`, whose thread entry is called by the platform's convention as pthreads calls it. Dependencies are pinned in `mach.toml`, and `dep/` is no longer tracked (mach#5311).

## [0.1.0] - 2026-12-04

### Added
- std's thread backend over `pthread_create`, so `std.sync.thread.spawn` works in a loader-hosted linux process and its threads carry every module's thread-locals and the C runtime's per-thread state. Importing `posix_threads.backend` once puts it in the link. `Config.stack_commit` is refused as `unsupported`, and the module is empty on darwin, windows and static linux executables, which never consult it (#1).
- The C library is stated as a shared system link and exported, so a program that imports the backend binds libc through it with no C compiler (#4).
- `demo/hosted` runs the backend end to end in a loader-hosted process, with and without it installed (#1).

### Changed
- Builds with mach `^7.7` and std `^10.5.0`. CI and releases use mach 7.8.0 (#7).
