# Drug Interaction Checker

A clinical safety system that checks whether a proposed drug would create harmful interactions with a patient's current medications.

## Problem Domain

When a physician prescribes a new drug, the system must:

1. **Pairwise check** — Does the proposed drug interact dangerously with any single current drug?
2. **Triplet check** — Does the proposed drug create a dangerous 3-drug combination?
3. **Substitution** — If dangerous, can we swap one current drug to make the prescription safe?

See [`docs/PROBLEM.md`](docs/PROBLEM.md) for the full specification and [`docs/DESIGN.md`](docs/DESIGN.md) for architectural constraints.

## Setup

```bash
# Install dependencies
uv sync

# Run tests
uv run pytest tests/ -v

# Run with coverage
uv run pytest tests/ -v --cov=src --cov-report=term-missing
```

## Project Structure

```
src/drug_checker/     # Implementation
tests/                # Test suite
docs/
  PROBLEM.md          # Problem specification (3 parts, iterative)
  DESIGN.md           # Architectural constraints and safety requirements
```
