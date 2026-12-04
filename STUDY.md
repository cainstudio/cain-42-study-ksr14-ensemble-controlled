# ksr14-ensemble-controlled-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001610 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T21:59:36Z |
| Merkle root | `87a23c58cd54320bd55a359b30dc6370496d47d2ef4c39af1adf2891c33d7b44` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **SUPPORTED** |
| Files | 9 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr14-ensemble-controlled-2026-12-01/`.

## Contents

- `KSR14_FREEZE.json`
- `KSR14_PREREGISTRATION.json`
- `KSR14_REPORT.json`
- `KSR14_REPORT.md`
- `KSR14_ROWS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `VERIFICATION_RESULTS.json`
- `verify_ksr14_offline.py`
