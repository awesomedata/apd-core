# Review label taxonomy

Label family `review/*` for GitHub issues and PRs, marking **criteria left
unmet** by a review run under `.agents/rules/quality-control.md`. Apply the
label(s) matching every FAIL/WARN/BLOCKED finding in the review report — one
PR can carry multiple labels. PASS findings get no label.

Apply with:

```bash
gh pr edit <id> --repo awesomedata/apd-core --add-label "review/<name>"
```

## Finding labels (map 1:1 to review findings)

| Label | Finding status | Trigger (rule) |
|---|---|---|
| `review/registration-wall` | FAIL | §1 — download requires login, signup, waitlist or purchase (evidence: anonymous GET → 401/403 or redirect to /login, /signup, /pricing, /waitlist; HF `gated: true`) |
| `review/promotion` | FAIL (auto-reject) | §2 — ad/spam/reputation farming; dataset mainly funnels traffic to the submitter's site (CashbackHunter/Dexpion pattern) |
| `review/indirect-link` | FAIL | §3 — `homepage` points at a page that *uses* the dataset, not the repository holding it |
| `review/metadata-invalid` | FAIL | §4 — `tests/validate.py` failure: missing `title`/`homepage`/`category`, category-folder mismatch, unparseable YAML |
| `review/dead-link` | FAIL | §1/§4 — `homepage` or source URL unreachable (404/5xx); removal candidate per CONTRIBUTING §4 |
| `review/evidence-missing` | WARN | No external evidence of value/notability after documented searches (arXiv, DOI, Kaggle, HF, web) |
| `review/blocked` | BLOCKED | Target site unreachable from the review environment; check inconclusive — re-run before deciding |

## Verdict labels (exactly one per concluded review)

| Label | Verdict | When |
|---|---|---|
| `review/reject` | REJECT | Unmet criteria unfixable (promotion, hard registration wall) or author unresponsive |
| `review/needs-changes` | REQUEST CHANGES | Issues are fixable; author may update and re-request review |

Verdict labels summarize the report; finding labels keep the specifics. A
REJECT with `review/promotion` + `review/indirect-link` reads as "rejected
because it's traffic farming via a landing page".

## Triage label (not a finding or a verdict)

| Label | Status | When |
|---|---|---|
| `review/probable` | Awaiting maintainer | No unmet criteria found so far and the dataset looks promising; worth a maintainer's closer look before accepting |

`review/probable` is the one exception to "PASS findings get no label". It
is not an approval. Remove it when a verdict label is applied, and do not
combine it with a finding label.

## Rules of use

1. **Evidence first**: only apply a finding label after the supporting
   evidence is recorded in `.review/<task>/evidence/` and cited in
   `report.md`. The label description is a pointer, not the record.
2. **Remove labels on re-review**: when the author fixes an issue, re-run
   the affected phase and drop the label only if the new evidence passes.
3. **BLOCKED is temporary**: `review/blocked` must be resolved (retried,
   or escalated to a maintainer with network access) before a verdict
   label is applied.
4. **Do not stack verdict labels**: `review/reject` and
   `review/needs-changes` are mutually exclusive.
5. Existing repo labels (`Probable AI`, `Need improvement`) remain
   complementary: `Probable AI` flags authorship; `review/*` flags the
   specific unmet criteria.
