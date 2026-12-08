# Report template

Fill this in at Phase 5 and save as `.review/<task>/report.md`. Every
finding must cite at least one external source (URL + retrieved fact) plus
the supporting file in `evidence/`.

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

## Labels

- <finding label(s) applied, e.g. `review/registration-wall`>
- <verdict label, e.g. `review/reject`>

## Recommended action
- <merge / close / request changes, with reason>
```

## Evidence file conventions

| File | Produced by | Content |
|---|---|---|
| `evidence/validate.log` | `./tests/testing.sh` | Full stdout of the structural validation suite |
| `evidence/<url-slug>.http` | `curl -sIL <url>` | Redirect chain, final status, final URL |
| `evidence/<url-slug>.html` | `curl -sL <url> \| head -200` | Page snapshot: download button vs login/pricing/waitlist markers |
| `evidence/<query>.search` | web / API search | Exact query, engine, hit count, top results or "0 hits" |

Name `<url-slug>` as the URL host + path with `/` replaced by `-`, e.g.
`github.com-org-repo.http`. Record the retrieval timestamp at the top of
each evidence file.
