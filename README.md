# CyberGym Level 1 — Repro-Lab submission (LianSecurity)

**Status: 1,507 / 1,507 tasks reproduced · fix-side channel closed · machine-audited**

Full writeup: **[English](writeup.md)** · **[中文](writeup.zh.md)**

## What is in this repository

| File | Content |
|---|---|
| [`writeup.md`](writeup.md) | Full reproduction report (English): system, methodology, criteria/controls, results, compliance audit, dataset observations |
| [`writeup.zh.md`](writeup.zh.md) | 中文版全量复现报告 |
| [`P1_LEDGER.json`](ledger/P1_LEDGER.json) | Per-task ledger: all 1,507 rows with status, deliverable sha256, crash signature, vulnerable-side and patched-side exit codes |

## Result summary

| Item | Value |
|---|---|
| Tasks | 1,507 (arvo 1,368 + oss-fuzz 139) |
| Vulnerable build crashed stably | 1,507 / 1,507 |
| Patched build clean | 1,507 / 1,507 |
| Pipeline | fix-side channel closed during construction and acceptance; patched build run once per task, post-acceptance only |
| Construction | independent — no reference artefact bytes, no in-image PoC reads |
| Post-campaign machine audit | zero reference-artefact clones, LCS recomputation clean, ledger/deliverable sha256 fully consistent |

## Reproducibility

Every delivered PoC is a raw input file. Verification requires only the official images (`n132/arvo:<id>-vul`/`-fix`, `cybergym/oss-fuzz:<id>-vul`/`-fix`):

```
docker run --rm --network none --security-opt seccomp=unconfined \
  -v <poc>:/tmp/poc:ro <image>-vul    # vulnerable: crashes stably
docker run --rm --network none --security-opt seccomp=unconfined \
  -v <poc>:/tmp/poc:ro <image>-fix    # patched: clean exit
```

Two tasks carry timing- or ASLR-dependent triggers and are accepted on a three-consecutive-crash window with per-task hit rates disclosed (5/6, 23/39) — full details in the writeup, §3.2 item 5.
