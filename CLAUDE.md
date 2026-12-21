# CLAUDE.md — Submission Guide (`ai-awesome/v1.2`)

`buttercannfly/awesome-ai-tools` runs automated CI quality checks (live URL, non-archived/non-fork GitHub check, active maintenance window, account anti-spam check, duplicate & anti-fluff checks) and auto-merges valid submissions in ~20 seconds (no starring required).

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

Do **not** edit `README.md`, `index.json`, or `llms.txt` directly — CI regenerates them from `entries/*.json`.
