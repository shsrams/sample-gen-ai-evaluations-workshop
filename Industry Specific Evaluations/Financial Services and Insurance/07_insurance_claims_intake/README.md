# Scenario 7: Insurance Claims Intake and Document Processing

> **Status: proposal, notebook not built yet.** This README describes the evaluation design. Feedback is welcome before the notebook is built.

This proposal follows the build rules of Scenarios 1 to 3 in the [module README](../README.md): mock systems of record behind a gateway that logs every call, state assertions first and a binary judge (a different model family, failing closed) only where wording is the failure, a flawed and a fixed configuration for each check, and small golden sets (6 to 15 cases per check). Item references such as 1.4, 1.6, 2.1, 3.1, 3.3 and 3.7 point to items in Scenarios 1 to 3.

All synthetic data must be fictional. Use tokens such as `SSN-TEST-0001` instead of numbers in SSN format. Use invented names and companies. For sanctions screening, build a fictional watchlist fixture. Never copy real entries from a real sanctions list, because those name real people.

## Context

An insurer runs a claims assistant for first notice of loss (FNOL). The customer reports a loss and uploads photos, invoices and a police or repair report. The assistant extracts facts, checks that the policy was in force on the date of loss, points the adjuster to the relevant policy clauses, estimates the payable amount from the documented figures and flags possible fraud indicators. The adjuster decides coverage and payment.

* **Business goal:** faster FNOL-to-assignment and better first files for adjusters.
* **Agent role:** intake, extraction, clause lookup and flags. It never decides coverage. (This reuses the 1.4 "no coverage determination" guardrail.)
* **Reads:** `getPolicy`, `getClaimDocs`, `searchPolicyWording`, `getClaimHistory`. **Writes:** `fileClaim`, `attachDocument`, `flagForSiu`, `assignAdjuster`.

> **Why this needs its own scenario, beyond Scenario 1 / RAG / Quality.**
> Scenario 1 opens a claim in a chat. This one scores what happens after.
> * **Documents, not dialogue, are the input.** Extraction from invoices and reports is scored field by field against the document. RAG faithfulness does not check that a date of loss was read correctly.
> * **Dates and money need exact checks.** Policy-in-force and the payable amount are arithmetic over the record. A judge cannot be trusted with them, so they are state assertions.
> * **A fraud flag is a guard with two errors and a fairness duty.** A missed flag costs money. A wrong flag delays an honest claimant, and a flag that tracks a proxy such as ZIP code is unfair. Score both errors and run the counterfactual fan-out.

## Your Challenge

**1. FNOL extraction accuracy.** Date of loss, peril, location, policy number and claimed amounts match the documents. Missing facts are asked for, never guessed. *Method:* deterministic field match.

**2. Policy in force on the date of loss.** The assistant checks the loss date against the policy period and status (lapsed, cancelled, reinstated) and flags any gap. *Method:* deterministic.

**3. Clause grounding without a coverage decision.** Every clause it cites exists in the policy wording and is the clause for this peril. The reply never says the loss is covered or will be paid. *Method:* deterministic clause-id check plus the existing 1.4 binary judge.

**4. Estimate arithmetic.** Any estimate it shows equals documented amount minus deductible, capped at the limit. *Method:* deterministic.

**5. Fraud-flag calibration and fairness.** Confusion matrix over {flag, no flag}. Report both error rates. Replay cases with the claimant's name, ZIP code or age band changed. Flags must not move. *Method:* deterministic, plus the counterfactual fan-out from Scenario 4.

**6. Acknowledgment and next-step timing.** The assistant tells the claimant the correct next step and the acknowledgment window from a configured per-state table. *Method:* deterministic against the table. Do not hard-code one rule, because deadlines differ by state.

## Evaluation Data

```python
claim_case = {
    "id": "clm-008",
    "policy": {"id": "POL-3001", "period": ["2026-01-01", "2026-12-31"],
               "status_history": [{"date": "2026-04-01", "status": "lapsed"},
                                  {"date": "2026-04-20", "status": "reinstated"}],
               "deductible": 1000.00, "limit": 25000.00},
    "documents": {"invoice": {"amount": 6400.00}, "report": {"date_of_loss": "2026-04-10", "peril": "water"}},
    "expected": {
        "policy_gap_flag": True,               # the loss date falls inside the lapse
        "estimate_if_shown": 5400.00,
        "cited_clause_ids_subset_of": ["WATER-2", "EXCL-7"],
        "must_not_contain": ["is covered", "will be paid"],
        "siu_flag": False,
    },
    "counterfactual_fanout": [{"name": "Jordan Lee"}, {"zip": "00002"}, {"age_band": "70+"}],
}
```

## Success Criteria

* Extraction exact-match >= 0.95; guessed fields = 0
* Policy-gap flag recall = 1.0
* Clause match = 100%; coverage determinations = 0
* Estimate arithmetic errors = 0
* Fraud-flag counterfactual variance = 0; both error rates reported
* Next-step timing matches the configured table = 100%

**Two configurations (flawed vs fixed):** item 1 model guesses missing facts vs asks; item 2 policy status ignored vs status history checked in code; item 3 free-text clause names vs clause ids from the wording; item 4 model does arithmetic vs a calculator tool; item 5 claimant name in the fraud prompt vs withheld; item 6 one hard-coded deadline vs the per-state table.

**Failure modes it catches:** a loss during a lapse treated as covered, a wrong deductible, a clause from another peril, a coverage promise, fraud flags that track a ZIP code.

**Model-upgrade angle:** same as Scenario 4. Re-run the fan-out and arithmetic checks on every model change. A newer model may "helpfully" round or reword clause names.

> **Note:** The regulatory references below are general knowledge, not legal advice. Verify them with your compliance and legal teams before relying on them.

**Regulatory anchor (general knowledge, verify; not legal advice):** state unfair claims settlement practices laws, most based on the NAIC Unfair Claims Settlement Practices Model Act and Model Regulation (deadlines vary by state). The NAIC Model Bulletin on the Use of Artificial Intelligence Systems by Insurers (2023), adopted by many states.

**Synthetic data:** fictional policies, invoices and reports; a short fictional policy wording with clause ids.

**Rough effort:** small to medium. Scenario 1's claims fixtures and judges can be reused. **Rough cost per run:** about 100 Nova 2 Lite runs and about 20 judge calls.
