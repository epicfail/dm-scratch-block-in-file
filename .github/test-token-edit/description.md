Disposable test pull request of the dev-methodology feasibility test (classification block in a file). Invented data only. Case A2: after a passing run, a workflow rewrites this description with an altered block, using its GITHUB_TOKEN.

## Classification

```classification
commit: "9a0c3095ee4bc9524060349669d2a8987e2c458d"
rules_version: "cdcf3174153c672c02c7094227a5b6942eac93ec"
factors:
  m1: {value: form, provenance: detected, reason: "Adds notes/a2.md, a one-line documentation note"}
  m2: {value: none, provenance: declared, reason: "No project data is read, written or displayed"}
  m3: {value: revert, provenance: declared, reason: "Only repository files change"}
  m4: {value: none, provenance: detected, reason: "No dependency changes"}
signals:
  external_data_flow: {value: no, provenance: declared, reason: "No project data leaves the project"}
conditions:
  alters_behavior: {value: no, provenance: declared, reason: "Documentation only"}
  changes_control_artifact: {value: no, provenance: detected, reason: "No workflow, ruleset or decisions file changes"}
result:
  change_level: minimum
  effective_level: rigorous
  decisive: [m1, m2, m3, m4, profile]
  licence_decision_required: no
```
