# Quality Control Rules for PR Review

This rule file defines the review principles for pull requests adding or
updating dataset entries in `apd-core`, with special attention to
AI-agent-generated submissions. It encodes the "high quality" criteria from
`CONTRIBUTING.md` and aligns with the automated checks in `tests/validate.py`
and the nightly link check in `.github/workflows/validate-links.yaml`.

## 1. Direct downloadability — no walls

The dataset must be **directly downloadable from the linked site**:

- The `homepage` (and any download link) must resolve to the actual dataset
  or its repository — not a landing page, paywall, or marketing site.
- **No login / registration / sign-up walls**: if a user must create an
  account, join a waitlist, or request access before downloading, the entry
  fails review.
- **No purchase walls**: datasets behind paid tiers or one-time purchases
  are out of scope for this list.

## 2. No promotion, spam, or reputation farming

Per `CONTRIBUTING.md`: **No advertisement! No Spam! No reputation promotion!**

- If the dataset appears to exist primarily to **send traffic to the
  submitter's website, tool, or service**, reject it as promotion.
- This pattern is common with agent-created datasets. Past examples: the
  **CashbackHunter / Dexpion** style of submission
  ([#1410](https://github.com/awesomedata/apd-core/pull/1410),
  [#1423](https://github.com/awesomedata/apd-core/pull/1423)), where a thin
  or scraped dataset is used as a vehicle to funnel visitors to a
  commercial site. Treat this pattern as an automatic reject.
- For less obvious cases, ask two questions:
  1. **If the publisher's site vanished tomorrow, would this still be a
     dataset worth listing?** If not, reject it. Typical failures: tiny
     tables, samples of data kept elsewhere, and price lists that go stale
     without the publisher. For data hosted only on the publisher's own
     site, judge whether the data has value of its own.
  2. **Does the entry lead to a site that has the data but also promotes
     products or services for purchase?** This includes paid plans and
     affiliate or referral offers; ordinary display ads alone do not count.
     Treat it as a strong sign that the entry exists to bring in customers,
     and reject it unless the dataset is clearly valuable in its own right.
     Borderline cases go to a maintainer.
- Watch for: datasets whose `homepage` is a commercial blog/landing page
  rather than the data itself; entries whose titles or descriptions read
  like ads; submitters linking their own tooling around the dataset instead
  of the dataset.

## 3. Link to the repository, not pages that use the data

If a site *makes use of* datasets stored on GitHub, Hugging Face, or a
similar host, the entry must **point directly at the repository** that
contains the data — never at the page that merely *uses* the datasets.

- ✅ `https://github.com/<org>/<repo>` or
  `https://huggingface.co/datasets/<org>/<name>`
- ❌ `https://<company-site>.com/blog/our-dataset` or a product page that
  embeds/visualizes the data.

## 4. Valid metadata structure

Every entry must pass the automated validation suite:

- **Required fields** (enforced by `tests/validate.py`):
  - `title` — non-null
  - `homepage` — non-null
  - `category` — non-null, and must **exactly match the folder name** under
    `core/` where the YAML file lives (e.g., `core/Government/NEW_DATASET.yml`
    must declare `category: Government`).
- **YAML must parse** — malformed YAML raises an error in validation.
- **Links must stay live** — the nightly `validate-links.yaml` workflow
  checks that `homepage` URLs resolve. Entries with dead links are removed
  after a grace period without an update (per `CONTRIBUTING.md` §4).
- Run locally before approving:
  ```bash
  ./tests/testing.sh
  ```

## Review checklist (quick reference)

For each PR adding/updating a dataset entry:

1. [ ] YAML parses; `title`, `homepage`, `category` present; `category`
       matches the folder name.
2. [ ] `homepage` points at the dataset repository (GitHub / Hugging Face /
       direct data page), not a page that uses the dataset.
3. [ ] Dataset is directly downloadable — no login, registration, or
       purchase required.
4. [ ] No advertisement / spam / traffic-farming intent (reject
       CashbackHunter/Dexpion-style submissions on sight); passes both
       promotion questions in §2.
5. [ ] Links resolve (spot-check; nightly workflow catches the rest).
6. [ ] Local test suite passes: `./tests/testing.sh`.
