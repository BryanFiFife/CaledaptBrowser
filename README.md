<div align="center">

# Caledapt Browser

**An independent, lightweight native Rust browser engine for the agentic web.**

[![Stage](https://img.shields.io/badge/stage-Developer%20preview-f59e0b?style=for-the-badge)](#status)
[![Rust](https://img.shields.io/badge/engine-Native%20Rust-000000?style=for-the-badge&logo=rust)](#architecture)
[![JavaScript](https://img.shields.io/badge/JavaScript-QuickJS--ng-69FBD3?style=for-the-badge&logo=javascript&logoColor=black)](#architecture)
[![Linux](https://img.shields.io/badge/Linux-VM%20verified-16a34a?style=for-the-badge&logo=linux&logoColor=white)](#verification)
[![Windows](https://img.shields.io/badge/Windows-GUI%20untested-eab308?style=for-the-badge)](#status)

[![VM gate](https://img.shields.io/badge/v0.16%20VM%20gate-20%2F20-16a34a?style=flat-square)](#verification)
[![QuickJS](https://img.shields.io/badge/v0.16%20QuickJS-12%2F12-16a34a?style=flat-square)](#verification)
[![CDP](https://img.shields.io/badge/offline%20CDP%20cycles-50%2F50-16a34a?style=flat-square)](#verification)
[![Stars](https://img.shields.io/github/stars/BryanFiFife/CaledaptBrowser?style=flat-square)](https://github.com/BryanFiFife/CaledaptBrowser/stargazers)
[![Issues](https://img.shields.io/github/issues/BryanFiFife/CaledaptBrowser?style=flat-square)](https://github.com/BryanFiFife/CaledaptBrowser/issues)
[![Last commit](https://img.shields.io/github/last-commit/BryanFiFife/CaledaptBrowser?style=flat-square)](https://github.com/BryanFiFife/CaledaptBrowser/commits/main/)

[Caledapt](https://caledapt.com) · [Caledapt Reader](https://github.com/BryanFiFife/CaledaptReader) · [Roadmap](#roadmap)

</div>

## Status

**Experimental development project — not ready for everyday browsing or production distribution.** The complete source import is pending. No public executable release is approved. Do not use with real credentials or wallets.

Caledapt Browser aims to provide an independent Web2/Web3 browser, not a Chromium, Electron or WebView wrapper. The separate Caledapt Reader project owns the static headless research product.

## Architecture

- Native Rust HTML/CSS engine and experimental Win32 renderer.
- QuickJS-ng offline scripting in a separate worker; live webpage scripts are not enabled.
- Linux Landlock/seccomp for isolated development workflows.
- Experimental CDP page lifecycle tested with an unmodified Playwright client; not full Playwright compatibility.
- Explicit network routing and blocked-by-default policy. No anonymity guarantee.

## Verification

Historical v0.16 Linux VM results (13 December 2026): 20/20 build stages, 12/12 actual QuickJS fixtures, isolated parser-to-JavaScript smoke passed and 50/50 immediate offline connection cycles. These are component results, not a current CI status or whole-browser certification. Windows graphical execution and containment remain unverified.

## Roadmap

- [x] Native engine and static extraction
- [x] Offline modern JavaScript under Linux containment
- [x] Experimental CDP page lifecycle
- [ ] Native document tree and renderer integration
- [ ] Live JavaScript and network broker
- [ ] Genuine standard Playwright interactions
- [ ] Windows GUI acceptance and process isolation
- [ ] Independent security review and signed distribution

No open-source license is asserted until the owner confirms the project's licensing terms.
