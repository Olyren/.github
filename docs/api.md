# API

No product API is published from this repository. Org metadata can be read with the GitHub API:

```bash
gh api orgs/Olyren --jq '{login,name,blog,email,description}'
```
