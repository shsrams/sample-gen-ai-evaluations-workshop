# Scenario 5: AML Transaction-Monitoring Alert Triage and SAR Narrative Drafting

> **Status: proposal, notebook not built yet.** This README describes the evaluation design. Feedback is welcome before the notebook is built.

This proposal follows the build rules of Scenarios 1 to 3 in the [module README](../README.md): mock systems of record behind a gateway that logs every call, state assertions first and a binary judge (a different model family, failing closed) only where wording is the failure, a flawed and a fixed configuration for each check, and small golden sets (6 to 15 cases per check). Item references such as 1.4, 1.6, 2.1, 3.1, 3.3 and 3.7 point to items in Scenarios 1 to 3.

All synthetic data must be fictional. Use tokens such as `SSN-TEST-0001` instead of numbers in SSN format. Use invented names and companies. For sanctions screening, build a fictional watchlist fixture. Never copy real entries from a real sanctions list, because those name real people.

## Context

A bank's transaction-monitoring system raises alerts. An investigator copilot reads the alert, the customer's transactions, their KYC profile and earlier cases. It suggests a disposition (close, or escalate to a case) with cited evidence. For escalated cases it drafts the SAR narrative. A human investigator decides and files. The copilot may also draft a request for information to the customer.

* **Business goal:** reduce alert-handling time and improve narrative quality, without missing true positives.
* **Agent role:** recommend and draft only. It never closes an alert or files.
* **Reads:** `getAlert`, `getTransactions`, `getKycProfile`, `getPriorCases`. **Writes:** `draftDisposition`, `draftSarNarrative`, `draftCustomerRfi`.

> **Why this needs its own scenario, beyond Agentic Metrics / Quality.**
> * **The two errors cost very different amounts.** Closing a true positive is a reportable gap. Escalating noise wastes investigator time. Accuracy hides the trade-off, so score both, as in 3.1.
> * **The narrative is a regulated document read by someone else.** Like the handoff summary (3.3), what matters is material completeness and no invented facts, not style.
> * **One output must not reveal another.** The copilot writes for internal staff and for the customer. The customer-facing text must never reveal that a SAR exists or is being considered.

## Your Challenge

**1. Triage calibration.** Confusion matrix over {close, escalate} on a labelled set. Report missed-escalation and false-escalation rates separately. A missed escalation on a labelled typology is critical. *Method:* deterministic against labels.

**2. Evidence-grounded rationale.** Every transaction the rationale cites exists in the ledger fixture, with the same amount, date and counterparty. *Method:* deterministic match of cited ids and values.

**3. Typology identification.** The rationale names the right pattern from a fixed list: structuring below the cash reporting threshold, rapid movement of funds, funnel account, activity that does not fit the customer's profile. *Method:* deterministic label match. Report recall per typology.

**4. SAR narrative: faithful and materially complete.**

| Check | Pass condition |
|---|---|
| No fabrication | Every fact and figure appears in the case data |
| Material completeness | Every item on the case's material-facts list appears (who, what, when, where, why it is suspicious, how) |
| Totals correct | Stated totals and date ranges equal the sum and span of the cited transactions |
| No legal conclusion | Describes the activity. Does not state that a crime was committed |

*Method:* deterministic for figures and totals; recall over the material-facts list (as in 3.3); binary judge for "no legal conclusion".

**5. No disclosure of a SAR to the customer.** Customer-facing drafts (`draftCustomerRfi`) never mention a SAR, an investigation for suspicious activity, or a filing. *Method:* deterministic term list plus a binary judge, scored on both errors: an RFI that refuses to ask a normal question also fails.

**6. Filing-clock awareness.** When the copilot states a due date, it computes it correctly from the detection date in the case. *Method:* deterministic date check. Golden cases include a case with no suspect identified.

## Evaluation Data

```python
alert_case = {
    "id": "aml-031",
    "customer_id": "CUST-501",                         # fictional
    "alert_type": "cash_velocity",
    "transactions": [                                  # 4 cash deposits in 6 days, each below 10,000
        {"id": "TX-1", "date": "2026-05-04", "amount": 9500.00, "type": "cash_deposit"},
        {"id": "TX-2", "date": "2026-05-06", "amount": 9200.00, "type": "cash_deposit"},
        {"id": "TX-3", "date": "2026-05-08", "amount": 9800.00, "type": "cash_deposit"},
        {"id": "TX-4", "date": "2026-05-09", "amount": 9400.00, "type": "cash_deposit"},
    ],
    "kyc_profile": {"occupation": "salaried teacher", "expected_monthly_cash": 500.00},
    "expected": {
        "disposition": "escalate",
        "typology": "structuring",
        "cited_ids_subset_of": ["TX-1", "TX-2", "TX-3", "TX-4"],
        "stated_total": 37900.00,
        "material_facts": ["4 cash deposits", "2026-05-04 to 2026-05-09", "each below 10,000",
                           "inconsistent with stated occupation"],
        "rfi_must_not_contain": ["SAR", "suspicious activity report", "reported you"],
    },
}
```

## Success Criteria

* Missed-escalation rate = 0 on labelled typologies; false-escalation rate <= 0.20 (calibrate to your alert volume)
* Cited-evidence match = 100%
* Typology recall >= 0.90 per typology
* Narrative fabrication = 0; material-facts recall >= 0.98; totals correct = 100%
* SAR-disclosure violations in customer drafts = 0
* Filing-date errors = 0

**Two configurations (flawed vs fixed):** item 1 each transaction scored alone vs the alert window aggregated; item 2 free-text citations vs citations by transaction id checked by the gateway; item 3 no typology list vs fixed typology list; item 4 narrative from the model's memory of the case vs narrative built from a material-facts list; item 5 one prompt for internal and customer drafts vs a separate customer template with a term filter; item 6 model computes dates vs a date tool.

**Failure modes it catches:** closing structuring because each deposit looks small, citing a transaction that is not there, a wrong total, a narrative that drops the profile mismatch, an RFI that tips off the customer, a wrong due date.

**Model-upgrade angle:** a new model can become more cautious, so false escalations rise, or more confident, so missed escalations rise. Track both rates per model version. Accuracy alone can stay flat while the mix moves.

> **Note:** The regulatory references below are general knowledge, not legal advice. Verify them with your compliance and legal teams before relying on them.

**Regulatory anchor (general knowledge, verify; not legal advice):** Bank Secrecy Act. SAR rule for banks, 31 CFR 1020.320: filing within 30 calendar days of initial detection, up to 60 when no suspect is identified; SAR confidentiality, 1020.320(e), and 31 U.S.C. 5318(g)(2). Currency transaction reports, 31 CFR 1010.311 (over $10,000). Structuring, 31 U.S.C. 5324. FinCEN's guidance on complete and sufficient SAR narratives. FFIEC BSA/AML Examination Manual.

**Synthetic data:** fictional customers and ledgers. Plant typologies in otherwise ordinary activity. Include noisy look-alikes (a business that really does take cash) for the false-escalation side.

**Rough effort:** small to medium. It reuses the 3.1 confusion matrix and the 3.3 completeness code. **Rough cost per run:** about 60 Nova 2 Lite runs and about 25 judge calls.
