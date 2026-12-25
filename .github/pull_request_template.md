## Catalog change

Describe the catalog change and the repository evidence behind it.

## Checklist

- [ ] The change only adds broad discovery or lifecycle information; per-server
      details stay in the server repository.
- [ ] The server repository is an `ashergarland/agent-tool-server-*` repository.
- [ ] `lifecycle` reflects the most conservative accurate status of the current
      repository contents.
- [ ] `summary` is factual, concise, and under 200 characters.
- [ ] Servers are sorted by `id` and each entry's `categories` are sorted.
- [ ] This change contains no credentials, deployment identifiers, or personal
      information.
- [ ] `npm run verify` passes locally.

## Advisory contract review

- [ ] Before any behavior change, proposed spec deltas and concrete positive and
      negative acceptance examples were identified for owner review; for an
      internal refactor, explain why behavior is unaffected.
- [ ] Affected owners and versions or revisions, checks run, evidence, and
      remaining gaps are recorded; the contract and guidance are synchronized in
      this PR.
