# Example 01 — Clone and verify allowlist

```bash
gh repo clone Olyren/.github
gh repo list Olyren --json name,visibility
```

Only `visibility=public` repos may be linked from `profile/README.md`.
