# Xiaobei 0974B-F Template Preference Sidecar Readonly Consumption V0 Review

This is an isolated review area for `0974B-0974F`.

## Scope

This package advances the template preference sidecar from a sealed synthetic file to a local readonly consumption preview. It does not bind Workbench/UI/backend/provider/memory/database.

## Stage Summary

```text
0974B=CONTRACT_PASS
0974C=PASS
0974D=PASS
0974E=GATE_PASS
0974F=SEALED
NEXT_STAGE=0975A_TEMPLATE_PREFERENCE_WORKBENCH_VISIBLE_PRESENTATION_SCOPE_CONTRACT
NEXT_STAGE_REQUIRES_EXPLICIT_DECISION=true
```

## Validation

Run from repo root:

```powershell
python -m py_compile scripts/validate_template_preference_store_sidecar_*0974*.py scripts/template_preference_sidecar_readonly_consumption_mapper_0974C.py
python scripts/validate_template_preference_store_sidecar_readonly_consumption_v0_seal_0974F.py --root . --external-dir reports/0974F_TEMPLATE_PREFERENCE_STORE_SIDECAR_READONLY_CONSUMPTION_V0_SEAL_20260607_092621
```

Expected marker:

```text
ALL_0974F_TEMPLATE_PREFERENCE_STORE_SIDECAR_READONLY_CONSUMPTION_V0_SEAL_CHECKS_OK
```

## Boundary

Local mapper read is allowed in `0974C`. Runtime read, agent read, Workbench read, provider call, memory read/write, database write, frontend/backend changes, scoring/export/deploy all remain false.
