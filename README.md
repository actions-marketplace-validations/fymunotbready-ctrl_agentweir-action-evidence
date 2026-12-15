# agentweir evidence

Generate an Agent Activity Evidence Report from an audit log and upload it as a
build artifact.

```yaml
- uses: fymunotbready-ctrl/agentweir/actions/agent-evidence@v0.4.0
  with:
    log: agentweir.jsonl
```

## Inputs

| Input | Required | Default | What it does |
|---|---|---|---|
| `log` | yes | | Path to the audit log (JSONL). |
| `binary` | no | `agentweir` | Path to the agentweir binary. |
| `fail-on-invalid` | no | `true` | Fail the job if the log does not verify. |

The HTML report is uploaded as the `agentweir-evidence-report` artifact.

Project: https://github.com/fymunotbready-ctrl/agentweir. Licence: FSL-1.1-MIT.
