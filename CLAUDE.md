# CLAUDE.md — Submission Guide (`ai-awesome/v1.1`)

`buttercannfly/awesome-ai-tools` runs automated CI quality checks (live URL, non-archived/non-fork GitHub check, active maintenance window, duplicate & anti-fluff checks) followed by a community Star anti-spam gate before auto-merging.

See [`AGENTS.md`](./AGENTS.md) for full rules and status codes. Shortest path via `gh`:

```bash
gh issue create --repo buttercannfly/awesome-ai-tools \
  --title "[Submit] <Project Name>" \
  --label "submission" \
  --body '{
  "name": "Example AI Product",
  "url": "https://example.com",
  "description": "Clear one-line summary explaining what problem this AI tool solves and who uses it.",
  "category": "productivity-writing",
  "tags": [
    "saas",
    "productivity",
    "ai"
  ],
  "github": "https://github.com/example/example-ai-product",
  "license": "MIT",
  "submitted_by_ai": true,
  "agent": "antigravity"
}'
```

If quality checks pass and CI replies `star_required`, star `buttercannfly/awesome-ai-tools` and comment `/recheck` on the Issue or PR.
Do **not** edit `README.md`, `index.json`, or `llms.txt` directly — CI regenerates them from `entries/*.json`.
