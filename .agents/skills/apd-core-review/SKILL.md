# apd-core-review

Review pull requests (especially AI-agent submissions) and existing production
dataset entries in `apd-core`, enforcing the quality principles from
`CONTRIBUTING.md` and `.agents/rules/quality-control.md` — **with external
evidence for every conclusion**.

## When to use

- A PR adds or updates one or more dataset entries under `core/`.
- A scheduled audit of existing production entries is needed.
- You need a structured, evidence-backed review report rather than a bare
  approve/reject.

## Inputs

| Input | Source |
|---|---|
| Target PR diff (files changed, submitter, PR body) | `gh pr view <id>` / `gh pr diff <id>`, or the local branch |
| Quality principles | `CONTRIBUTING.md` (§1–§4) |
| Review rules | `.agents/rules/quality-control.md` |
| Structural validation | `tests/validate.py`, `tests/testing.sh` |
| Link liveness | `.github/workflows/validate-links.yaml` (nightly) |
| Entry template | `PULL_REQUEST_TEMPLATE.yml` |

## Review procedure

Run these phases in order. **Every principle check must cite external
evidence** (URL + retrieved fact) supporting the conclusion. A conclusion
without evidence is invalid.

### Phase 0 — Setup

1. Create the review task folder:
   `.review/<YYYYMMDD-HHMMSS>-<slug>/` (slug = PR number or entry name).
2. Inside it, keep working notes in `notes.md`, fetched page snapshots /
   HTTP traces in `evidence/`, and the final `report.md`.

### Phase 1 — Structural validation (rule §4)

1. Fetch the PR diff or locate the production entry files.
2. For each changed/audited `core/<Category>/<NAME>.yml`:
   - YAML parses cleanly.
   - `title`, `homepage`, `category` are non-null.
   - `category` exactly matches the folder name under `core/`.
3. Run the local suite:
   ```bash
   ./tests/testing.sh
   ```
4. Record stdout in `evidence/validate.log`.

### Phase 2 — Link verification (rules §1, §3)

For every `homepage` (and any `sources[].access_url`):

1. Record the URL and final resolved URL (follow redirects).
2. Classify the target:
   - **Repository** — `github.com/<org>/<repo>`,
     `huggingface.co/datasets/<org>/<name>`, or a direct data page.
   - **Landing/product/blog page** — page that merely uses or advertises the
     dataset (rule §3 violation).
3. **External evidence — downloadability (rule §1)**: fetch the page
   (curl with a browser User-Agent) and verify from the response that the
   data is obtainable without login/registration/purchase. Evidence to
   capture in `evidence/`:
   - HTTP status + final URL after redirects (`curl -sIL <url>`).
   - Page snapshot (first ~200 lines of HTML) showing either a direct
     download link / release asset / "Download" button, **or** the opposite:
     a login form, "Sign up to download", "Request access", pricing table,
     or waitlist.
   - For GitHub/HF repo links: check the repo exists and contains actual
     data files (API: `https://api.github.com/repos/<org>/<repo>` →
     `size > 0`, or list release assets / tree contents). A repo that is
     only a README wrapper with no data is a §1/§2 red flag.
   - For Hugging Face: `https://huggingface.co/api/datasets/<org>/<name>`
     returns `200` and lists files.
4. **External evidence — registration wall test**: attempt an anonymous
   `HEAD`/`GET` on the direct download URL. A `200/302→200` anonymous
   response supports "no registration wall"; `401/403`, or a redirect to
   `/login`, `/signup`, `/register`, `/pricing`, `/waitlist` supports
   "registration/purchase wall — reject".
5. Spot-check 404s: any dead link fails review (nightly workflow would
   remove the entry later anyway).

### Phase 3 — Promotion / spam analysis (rule §2)

1. Compare the submitter identity with the dataset's owner domain:
   - If the `homepage` domain or repo owner matches the PR submitter's
     identity (username, email domain, linked site), treat as
     **self-promotion risk** and gather evidence.
   - **External evidence**: PR author profile (`gh pr view --json author`),
     the dataset site's "About/Team" page showing the same person/org, or
     the repo owner matching the submitter.
2. Detect the **CashbackHunter/Dexpion pattern** (thin or scraped dataset
     used as a vehicle to funnel visitors to a commercial site):
   - **External evidence**: page snapshot showing the dataset page is
     dominated by marketing copy, CTAs ("Try our tool", "Sign up"),
     affiliate/cashback links, or the dataset itself is a scrape of a
     commercial site's content.
   - A commercial landing page as `homepage` instead of the data itself is
     an automatic reject per rule §2.
3. Check title/description for ad-like language (superlatives, product
   pitches) — quote the offending text verbatim in the report.

### Phase 4 — Cross-checks with external sources

For each remaining principle, gather at least one piece of external
supporting evidence:

- **Uncommon / valuable (CONTRIBUTING §1)**: cite an authoritative third
  party — paper (arXiv/DOI), catalog entry (Kaggle, HF, Papers with Code),
  or domain index — showing the dataset is known and used. Absence of any
  external mention is itself evidence (record the searches performed and
  their empty results).
- **License/legality**: if `license` is declared, verify it appears in the
  repo/site (LICENSE file, HF metadata) — screenshot or quote.
- **Notability searches**: record the exact queries run (web search,
  `api.github.com/search/repositories`, HF API search) and their hit
  counts, so "no evidence of notability" is itself documented.

### Phase 5 — Report

Write `.review/<task>/report.md` with this structure:

```markdown
# Review report — <PR #id / production audit> — <date>

## Verdict
APPROVE | REJECT | REQUEST CHANGES

## Summary
<one paragraph: what was reviewed, key findings>

## Findings by principle
### <Principle / rule §N — name>
- **Status**: PASS | FAIL | WARN
- **Conclusion**: <one sentence>
- **Evidence**:
  - <URL> — <what was retrieved and what it shows>
  - <evidence file path in task folder>
- **Notes**: <optional context>

## Structural validation
- `./tests/testing.sh` result (log: `evidence/validate.log`)
- Per-file YAML checks

## Promotion analysis
- Submitter vs dataset owner comparison
- Ad-like language quotes (verbatim)

## External evidence index
| # | URL | Retrieved fact | Supports |
|---|-----|----------------|----------|
| 1 | ... | ... | §1 no-registration-wall |

## Recommended action
- <merge / close / request changes, with reason>
```

Supporting materials layout inside the task folder:

```
.review/<YYYYMMDD-HHMMSS>-<slug>/
├── report.md            # final report (required)
├── notes.md             # working notes
└── evidence/
    ├── validate.log     # tests/testing.sh output
    ├── <url-slug>.http  # curl -sIL traces
    ├── <url-slug>.html  # page snapshots (first ~200 lines)
    └── <query>.search   # notability / cross-check queries + results
```

## Evidence standards

- **Every PASS/FAIL conclusion in the report must cite at least one
  external source** (URL + retrieved fact). Internal reasoning alone is
  not acceptable.
- Evidence must be **reproducible**: include the exact command or query
  used (`curl -sIL ...`, API URL, search query) next to each item.
- Store raw fetched material in `evidence/` — do not let the report be the
  only record.
- If a site is unreachable from the review environment, record the
  attempt (command + error) and mark the check **BLOCKED** — do not guess.
- Evidence should be **recent**: note retrieval timestamps.

## Edge cases

- **GitHub repo exists but has no data files**: §1 FAIL (not directly
  downloadable) — cite the empty tree/release listing from the API.
- **HF dataset "gated"** (`gated: true` in HF API): registration wall →
  §1 FAIL, cite the API response field.
- **Redirect chains**: classify by the *final* URL; record every hop.
- **Existing production entries** (audit mode): same phases; dead links
  found by the nightly workflow can be used as evidence via the workflow
  run URL.
- **Judgment calls** (e.g., "valuable for a domain"): cite the strongest
  external reference found; if none exists, mark WARN with the documented
  empty-search evidence rather than a hard FAIL.
