# Drug Interaction Checker — Architectural Constraints

This is clinical software. The architecture must enforce safety at the type level, not through ad-hoc runtime checks scattered across the codebase.

---

## Core Principles

### 1. Parse, Don't Validate

Parse untrusted input into validated types at the system boundary. After construction, the type system guarantees safety. No downstream function should ever re-validate its inputs.

Every piece of external data must pass through a value type:

| Type | Wraps | Validates |
|------|-------|-----------|
| `DrugId` | int | Not bool, not string, not negative, coerced to plain `int` |
| `RiskScore` | float | Finite, in [0.0, 1.0], not bool, coerced to plain `float` |
| `DrugInteraction` | record | Valid field types, no self-interaction |
| `Prescription` | drug list | No duplicates, all valid DrugId |
| `DrugRegistry` | interaction DB | No duplicate pairs, not empty |

All domain types must be **immutable** after construction. Internal state must not be modifiable by external code.

### 2. Errors and Warnings Are Callbacks

The caller is **obligated** to acknowledge every safety alert. Alerts cannot be silently embedded in result objects that callers can ignore.

| Severity | Bypassable? | Example |
|----------|-------------|---------|
| ERROR | Never | Proposed drug has no interaction data — cannot assess safety |
| WARNING | Configurable | Current drug not in database — interactions cannot be assessed |

**Callback contract:**

- `on_alert(alert) -> bool` — caller receives the alert
- **ERROR:** callback is invoked (for logging/audit), then the system always raises. The callback's return value is ignored for errors.
- **WARNING:** if callback returns `True`, acknowledged and continues. If `False`, raises.
- **Default policy:** reject everything (strictest possible). Caller must explicitly opt into a permissive policy.

### 3. Post-Swap Safety Is a Three-Layer Check

When evaluating whether a drug substitution is safe, the system must verify all three layers:

1. **Pairwise** — proposed drug vs every drug in the new current list
2. **Triplets with proposed** — proposed drug + every pair from the new current list
3. **Internal triplets** — every combination of 3 within the new current list itself

A swap that resolves the original harmful triplet but creates a new internal one is not safe.

---

## Known Attack Surface

The following attacks have been identified through red-teaming. The implementation must defend against all of them.

| # | Attack Vector | Required Defense |
|---|--------------|------------------|
| 1 | Incomplete interaction database — `get_risk` returns 0.0 for unknown pairs, creating false sense of safety | Alert callbacks for unknown drugs |
| 2 | Unknown substitute drug — no interaction data, swap appears "safe" by default | Skip unknown substitutes + alert |
| 3 | Swap creates new pairwise danger with proposed drug | Three-layer post-swap check |
| 4 | String drug ID — `min("1", 2)` != `min(1, 2)`, lookup key mismatch | DrugId rejects non-int at parse boundary |
| 5 | Mutable risk threshold — code modifies threshold mid-check | Frozen constant |
| 6 | Cumulative sub-threshold risk — five triplets at 0.6 each individually "safe" but collectively dangerous | Known limitation (document, don't ignore) |
| 7 | Swap creates harmful triplet within the current list itself (not involving proposed drug) | Internal triplet check after swap |
| 8 | `bool` is a subclass of `int` in Python — `True == 1`, passes `isinstance(x, int)` | DrugId explicitly rejects `bool` before `int` check |
| 9 | Overlapping substitute groups — later group overwrites earlier | Set merge, not replace |
| 10 | Warning via `print()` — caller never sees it, silently proceeds with incomplete data | Callback-based alert system |
| 11 | Mutable internals behind `__setattr__` guard — attacker modifies dict/set after construction | `MappingProxyType` + `frozenset` for all internal collections |
| 12 | `int` subclass overrides `__eq__`/`__hash__` — drug ID compares as one value, hashes as another | `int(value)` coercion strips subclass before storage |
| 13 | `float` subclass overrides `__lt__`/`__gt__` — risk score lies about range checks | `float(value)` coercion BEFORE validation |
| 14 | `DrugInteraction` constructed directly (bypassing `parse()`) with raw values | `__post_init__` validates field types regardless of construction path |

---

## Complexity Targets

| Part | Time | Space | Notes |
|------|------|-------|-------|
| 1 — Pairwise | O(I + C) | O(I) | I = interactions, C = current drugs |
| 2 — Triplets | O(I + C²) | O(I) | All pairs from current list |
| 3 — Substitution | O(I + S·A·(C² + C³)) | O(I + G) | S = drugs in harmful triplets, A = substitutes per drug, G = substitute groups. C³ for internal triplet check. Acceptable for real prescription lists (5–20 drugs). |

---

## Known Limitations

These are identified concerns, scoped out of the initial implementation but documented for production consideration.

- **Cumulative sub-threshold risk (#6):** Five triplets at 0.6 each are individually "safe" but collectively dangerous. Production needs aggregate risk scoring across all combinations.
- **Resource exhaustion:** No input size limits. `combinations(drugs, 3)` is O(C³). A prescription list with 1,000 drugs means ~166M triplet checks. Production needs ceiling guards.
- **Concurrency:** Objects are immutable after construction (thread-safe for reads). But construction uses mutable intermediaries — two threads sharing the same raw input list where one mutates mid-iteration is a race condition.
- **PHI in error messages:** Drug IDs on a patient's prescription may constitute Protected Health Information. Production error messages must be safe to log without access controls.
- **Audit trail persistence:** The alert callback system provides a foundation for audit logging. Production requires tamper-evident, persistent storage (HIPAA/FDA requirements).
