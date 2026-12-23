# .github

Shared community files and one shared workflow for my repositories.

[![Shared checks](https://github.com/OxDurgeshxO/.github/actions/workflows/checks.yml/badge.svg)](https://github.com/OxDurgeshxO/.github/actions/workflows/checks.yml)

GitHub shows the security policy, contributing guide, code of conduct, issue forms and pull request template from here in each of my public repositories that has none of its own.

## Shared checks

[`reusable-checks.yml`](./.github/workflows/reusable-checks.yml) always runs a secret scan and a workflow lint. The `stack` input adds more:

| `stack` | Adds |
|---|---|
| `none` | Nothing |
| `node` | A dependency audit that fails on high or critical advisories, and an unused-code report |
| `python` | The same audit for exact (`==`) versions in `requirements.txt`, and a type report |

The two reports never fail the build. To use it, pin a commit from this repository:

```yaml
jobs:
  checks:
    uses: OxDurgeshxO/.github/.github/workflows/reusable-checks.yml@<commit-sha>
    with:
      stack: node
```

## Templates

[`templates/`](./templates) has optional outlines for design notes, test plans, reviews and releases.

## License

[MIT](./LICENSE)
