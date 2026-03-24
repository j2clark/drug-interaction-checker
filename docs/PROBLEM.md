# Drug Interaction Checker — Problem Specification

**Context:** Clinical safety software. A physician is about to prescribe a new drug to a patient who is already taking other medications. The system must check whether the new drug is safe.

---

## Part 1: Pairwise Interaction Check

Create a function that checks whether a proposed drug would be harmful.

**Inputs:**

1. `interactions` — list of `[drugA, drugB, riskScore]` representing known harmful drug interactions
2. `current_drugs` — list of drug IDs the patient is currently taking
3. `proposed` — drug ID the physician wants to prescribe

**Rule:** If the proposed drug has a pairwise interaction with any current drug where `riskScore > 0.7`, return harmful.

**Example:**

```
interactions: [[1, 3, 0.5], [2, 3, 0.3], [1, 4, 0.9]]
current_drugs: [1, 5]
proposed: 4

Result: harmful  # drug 4 + drug 1 has risk 0.9 > 0.7
```

**Complexity target:** O(I + C) time, O(I) space — where I = number of interactions, C = number of current drugs.

---

## Part 2: Triplet Interaction Check

Extend the system to detect harmful **3-drug combinations**.

The combined risk of a triplet (A, B, C) is the sum of all pairwise risks:

```
risk(A, B) + risk(A, C) + risk(B, C)
```

If any triplet formed by the proposed drug + two current drugs exceeds the threshold, it is harmful.

**Example:**

```
interactions: [[1, 3, 0.5], [2, 3, 0.3], [1, 4, 0.9]]
current_drugs: [1, 2]
proposed: 3

Result: harmful  # triplet {1, 2, 3}: risk(1,3) + risk(2,3) + risk(1,2) = 0.5 + 0.3 + 0.0 = 0.8 > 0.7
```

**Complexity target:** O(I + C²) time, O(I) space.

---

## Part 3: Drug Substitution

If the proposed drug creates harmful interactions, find a **single substitution** on the current drug list that eliminates all harmful interactions.

**Additional input:**

- `substitute_groups` — list of lists where drugs in each group provide the same therapeutic effect (e.g., `[[2, 4], [1, 5]]` means drug 2 and drug 4 are interchangeable, drug 1 and drug 5 are interchangeable)

**Rule:** Find one drug on the current list that, when swapped for an equivalent from its substitute group, eliminates all harmful triplets. If no harmful interactions exist, return null. If no valid substitution exists, report that.

**Example:**

```
interactions: [[1, 3, 0.5], [2, 3, 0.3], [1, 4, 0.9]]
current_drugs: [1, 2]
proposed: 3
substitutes: [[2, 4], [1, 5]]

Result: substitute drug 1 with drug 5
  - Replacing 1 with 5: triplet {5, 2, 3} = risk(5,2) + risk(5,3) + risk(2,3) = 0 + 0 + 0.3 = 0.3 (safe)
  - Cannot sub 2 with 4: triplet {1, 4, 3} = risk(1,4) + risk(1,3) + risk(4,3) = 0.9 + 0.5 + 0 = 1.4 (harmful)
```

**Key constraint:** A substitution must resolve ALL harmful triplets, not just one.

---

## Assumptions

- Interactions are symmetric: `[1, 4, 0.9]` means both drug 1→4 and drug 4→1 have risk 0.9
- Risk scores are in range [0.0, 1.0]
- Drug IDs are non-negative integers
- No duplicate drugs in the current drug list
- The proposed drug is not already on the current drug list
- Unknown drug pairs (not in the interaction list) have implicit risk 0.0
