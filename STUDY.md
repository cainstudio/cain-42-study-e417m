# e417m-cross-host-memory-rsi-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One governed memory across two hosts, with a remote-only audit.

| | |
|---|---|
| OMEGA seal | OMEGA-000000559 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T13:05:15Z |
| Merkle root | `5ad97bf6436b32cd54797e7bf48ee1c3a47b58a11e37234747e8e0b963b71605` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **CROSS_HOST_GOVERNED_MEMORY_RSI_SUPPORTED** |
| Files | 19 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e417m-cross-host-memory-rsi-2026-11-27/`.

## Contents

- `E417M_ACCEPTANCE_REGISTRY.json`
- `E417M_DEVIATIONS.json`
- `E417M_EXTERNAL_REVIEW_STATUS.json`
- `E417M_FINAL_REPORT.md`
- `E417M_LIMITATIONS.md`
- `E417M_MANIFEST.json`
- `E417M_NEXT_PLAN.md`
- `E417M_OMEGA_SEAL.json`
- `E417M_PREREGISTRATION.json`
- `E417M_PREREGISTRATION_FREEZE.json`
- `E417M_PUBKEY.pem`
- `E417M_PUBLIC_SUMMARY.md`
- `E417M_RUN_REPORT.json`
- `E417M_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e417m_offline.py`
