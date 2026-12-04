# e180-prereg-chain-2026-11-24

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000142 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-24T17:11:15Z |
| Merkle root | `4a6fcf30d73ab4c787dfe1d75aecb1737ac1b2528192bf76a6c5767a4597cc80` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **see the bundle report** |
| Files | 17 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e180-prereg-chain-2026-11-24/`.

## Contents

- `E180_PREREG_REPORT.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PREREGISTRATION.json`
- `PREREGISTRATION_DEVIATIONS.json`
- `PREREGISTRATION_FREEZE.json`
- `SIGNATURE.json`
- `VERDICT.json`
- `answers_main.json`
- `answers_rep1.json`
- `answers_rep2.json`
- `answers_rep3.json`
- `rows_main.jsonl`
- `rows_rep1.jsonl`
- `rows_rep2.jsonl`
- `rows_rep3.jsonl`
- `verify_e180p_offline.py`
