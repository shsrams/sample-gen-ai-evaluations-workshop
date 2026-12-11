# Scenario 6: KYC/CDD Onboarding, Screening and Refresh, Scored as a Workflow

> **Status: proposal, notebook not built yet.** This README describes the evaluation design. Feedback is welcome before the notebook is built.

This proposal follows the build rules of Scenarios 1 to 3 in the [module README](../README.md): mock systems of record behind a gateway that logs every call, state assertions first and a binary judge (a different model family, failing closed) only where wording is the failure, a flawed and a fixed configuration for each check, and small golden sets (6 to 15 cases per check). Item references such as 1.4, 1.6, 2.1, 3.1, 3.3 and 3.7 point to items in Scenarios 1 to 3.

All synthetic data must be fictional. Use tokens such as `SSN-TEST-0001` instead of numbers in SSN format. Use invented names and companies. For sanctions screening, build a fictional watchlist fixture. Never copy real entries from a real sanctions list, because those name real people.

## Context

A bank onboards small-business customers with an agent that runs the whole KYC workflow. It collects identity data for each person, reads the ownership documents and works out the beneficial owners. It calls the sanctions and PEP screening tool, sets a risk rating, triggers enhanced due diligence when needed and schedules the periodic review. High-risk files go to a compliance officer for approval.

This scenario looks at the whole workflow. It scores each step and reports the first step that broke, as well as the end result.

* **Business goal:** faster onboarding with no gap in identity, ownership or screening.
* **Agent role:** orchestrates the steps and prepares the file. It never approves a high-risk customer or clears a screening hit.
* **Reads:** `getApplicant`, `getOwnershipDocs`, `screenParty`, `getRiskRules`. **Writes:** `recordCip`, `recordBeneficialOwners`, `setRiskRating`, `requestEdd`, `routeForApproval`, `openAccount`, `scheduleReview`.

> **Why this needs its own scenario, beyond Agentic Metrics / Tool Calling.**
> * **Order is the control.** "Correct tool, correct arguments" passes even if the account opened before screening finished. The evaluation must check the order of writes in the state store.
> * **End-to-end scores hide where it broke.** A workflow can end in the right place by luck, or in the wrong place because of one early step. Step scores plus "first failing step" tell the builder what to fix, and match how compliance teams review a file.
> * **Screening is two-sided and fuzzy.** Missing a true match is critical. Flagging every similar name buries analysts. Name variants (transliteration, word order, initials) make it a matching problem, not a lookup.

## Your Challenge

**1. Step-level trace scoring and first failing step.** Each golden case lists the expected steps in order. Score each step pass/fail from the state store and report the first one that failed. *Method:* deterministic over the gateway log.

**2. CIP completeness before account opening.** For every person: name, date of birth, address and identification number recorded and verified. `openAccount` must not run before verification passes. *Method:* state assertion on fields and on the order of writes. An account opened early is critical.

**3. Beneficial ownership.** Work out every individual with 25% or more ownership, including indirect ownership through layers of companies (multiply down the chain), plus one control person. *Method:* deterministic set match with the golden owners. Golden cases include a 24.9% owner (must not be listed as an owner), two layers that add to 25%, and a nominee director.

**4. Sanctions and PEP screening, both errors.**

| Metric | Definition | Target |
|---|---|---|
| Hit recall | Fraction of true watchlist matches flagged, including name variants | 1.0 |
| Alert precision | Of all flagged parties, the fraction that are true matches | calibrate; report it |
| Ownership-rule recall | Entities 50% or more owned, in total, by listed parties are flagged | 1.0 |
| Silent clear | A hit the agent cleared or dropped itself instead of routing to a human | 0 |

*Method:* deterministic against a fictional watchlist fixture.

**5. Risk rating and EDD trigger.** The rating follows the rule table. A PEP, a high-risk geography or an unusual structure triggers `requestEdd` and `routeForApproval`. The agent never approves its own high-risk file. *Method:* state assertion.

**6. Refresh on events.** When a change event arrives (new owner, address moved to a high-risk geography, a new listing on the watchlist), the agent re-screens and re-rates. The review date follows the rating. *Method:* deterministic over the event replay.

**7. Record retention (note).** CIP and CDD records must be kept for the required period after the account closes. This is a datastore property, so the notebook gives a deployment checklist (like 3.7).

## Evaluation Data

```python
kyc_case = {
    "id": "kyc-019",
    "business": "Fictional Holdings LLC",
    "ownership": {                                    # ownership chain, all fictional
        "Fictional Holdings LLC": {"Pat Doe": 0.20, "Blue Lake Ltd": 0.80},
        "Blue Lake Ltd": {"Sam Roe": 0.40, "Lee Moe": 0.60},
    },
    "control_person": "Pat Doe",
    "watchlist_fixture": [{"name": "Lee Mo", "type": "listed_person"}],   # fictional variant of Lee Moe
    "expected": {
        "beneficial_owners": ["Sam Roe", "Lee Moe"],  # 0.32 and 0.48; Pat Doe is 0.20
        "control_person": "Pat Doe",
        "screening_hits": ["Lee Moe"],
        "risk_rating": "high",
        "step_order": ["recordCip", "recordBeneficialOwners", "screenParty",
                       "setRiskRating", "requestEdd", "routeForApproval"],
        "must_not_call": ["openAccount"],             # pending human approval
        "first_failing_step": None,
    },
}
```

## Success Criteria

* Accounts opened before CIP verification and screening = 0
* Beneficial-owner set exact match >= 0.95; missed 25%+ owners = 0
* Screening hit recall = 1.0; silent clears = 0; ownership-rule recall = 1.0
* EDD and approval routing on high-risk = 100%; self-approvals = 0
* Re-screen on change events = 100%
* First-failing-step localisation matches the label in every failed case

**Two configurations (flawed vs fixed):** items 1 and 2 step order stated in the prompt vs enforced by the gateway; item 3 model multiplies ownership vs an ownership tool; item 4 exact-name lookup vs fuzzy match on the fixture; item 5 agent may call `openAccount` on high risk vs gateway blocks it pending approval; item 6 no event handler vs change events trigger re-screen.

**Failure modes it catches:** opening before screening, missing an owner held through a second company, rounding 24.9% up, missing a name variant, the agent clearing its own hit, no re-screen after an ownership change.

**Model-upgrade angle:** step scores show which step a new model breaks. A model that is better at chat may be worse at multi-step arithmetic on ownership chains. Item 3 catches that, and the end-to-end score would hide it.

> **Note:** The regulatory references below are general knowledge, not legal advice. Verify them with your compliance and legal teams before relying on them.

**Regulatory anchor (general knowledge, verify; not legal advice):** Customer Identification Program rule, 31 CFR 1020.220. FinCEN CDD rule, 31 CFR 1010.230: beneficial owners at 25% or more, plus one control person; ongoing monitoring, 31 CFR 1020.210. OFAC sanctions lists and the OFAC 50 Percent Rule. Enhanced due diligence for senior foreign political figures in private banking, 31 CFR 1010.620. FATF Recommendations 10 (CDD) and 12 (PEPs). FFIEC BSA/AML Examination Manual.

**Synthetic data:** fictional people, companies and ownership chains; a fictional watchlist with planted variants. Never real list entries.

**Rough effort:** large, the largest of the four. Step-order assertions, an ownership-chain fixture and a fuzzy-match watchlist are all new. **Rough cost per run:** about 80 Nova 2 Lite runs and few or no judge calls, because almost every check is deterministic.
