# PHP Session Upload Progress & ASLR Research Harness

> **Disclaimer:** This repository is an archive for academic security research, isolated CTF lab testing, and defensive analysis only. Do not run or test any Proof of Concept (PoC) against systems or networks without explicit written authorization from the system owner.

## Overview

This repository documents a Python test harness created for studying PHP `PHP_SESSION_UPLOAD_PROGRESS` behavior and reproducing ASLR bypass PoC chains inside isolated Docker/local lab environments and authorized Attack-Defense CTF setups.

Instead of duplicating large payload buffers per worker during multi-instance lab verification, the harness uses a shared-payload architecture to reduce disk and I/O overhead during controlled experiments.

## Architecture & Engineering Notes

- **Shared Payload Storage:** Generates master test artifacts (`a.bin` at 1 MB and `b1.bin` at 33 MB) once per run and links them into isolated temporary working directories via filesystem hardlinks (~34 MB total footprint), with automatic cleanup on exit (`atexit` and interrupt handling).
- **Controlled Environment Probing:** Checks `display_errors` behavior using `PHPSESSID` and `PHP_SESSION_UPLOAD_PROGRESS` handling to distinguish between 8 MB and 128 MB lab configurations.
- **Worker Isolation & Reporting:** Coordinates concurrent lab verification threads with synchronized console logging, configurable socket timeouts, and structured JSON output (`scan_results.json`) for post-lab review.

## Repository Structure

```text
php-mass/
├── exploit.py                      # Main Python lab verification & concurrency harness
├── php2shell-bypass-aslr-exp/      # 8 MB memory-limit lab variant
│   └── exploit.py
└── php2shell-bypass-aslr-exp-latest/  # 128 MB memory-limit lab variant
    ├── exploit.py
    ├── out/
    └── pure/
```

## Mitigation & Hardening

To defend PHP deployments against session-upload and memory-corruption exploit chains:

1. **Keep PHP Updated:** Upgrade PHP 8.x runtime builds to patched versions addressing known engine and extension vulnerabilities.
2. **Disable Unused Session Upload Progress:** Set `session.upload_progress.enabled = Off` in `php.ini` if the application does not require session-based upload progress tracking.
3. **Disable Error Disclosure:** Set `display_errors = Off` and `expose_php = Off` in production environments so internal warnings and configuration behavior are not leaked.
4. **Enforce Strict Resource & Process Limits:** Restrict `memory_limit`, `upload_max_filesize`, `post_max_size`, and isolate PHP-FPM/Apache workers inside unprivileged, read-only containers with minimal outbound network egress.
