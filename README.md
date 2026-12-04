# KSR-14 — scale-100 bounded RSI

**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

Sealed evidence bundle: `ksr14-scale100-bounded-rsi-2026-12-02`.

- OMEGA seal: **OMEGA-000001620** (ALLOWED)
- Merkle root: `None`

## Verify

```bash
cd bundle
python3 -I verify_ksr14_offline.py .
```

The verifier imports no CAIN code. A seal certifies re-verification at sealing time; it is not an
external review. See `bundle/LIMITATIONS.md` and `bundle/MANIFEST.json`.
