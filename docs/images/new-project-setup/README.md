# Screenshots for `docs/new-project-setup.md`

Drop the captured images here using the filenames below. The guide already references these
paths, so once a file lands with the right name it renders in place.

**Source recording:** the *"Call with Cristina Raicovici"* KT session (WeatherPOC2 setup,
17 Jul 2026). Timestamps are positions in that recording where the relevant screen is on show.

| File | Screen to capture | Recording time |
|------|-------------------|----------------|
| `00-create-repo.png` | GitHub "New repository" form, name filled in | *(before recording)* |
| `01-branch-ruleset.png` | `Protect Main` ruleset — Active, target = default branch, four rules ticked | ≈ 00:21–01:50 |
| `02-app-repo-access.png` | Claude GitHub App → Repository access → *Only select repositories* → your repo | ≈ 03:40–05:00 |
| `03-github-pat-permissions.png` | Fine-grained PAT permissions: Contents / PRs / Workflows = R/W | ≈ 05:20–06:50 |
| `04-ado-create-project.png` | ADO New-project dialog, Advanced expanded — Git + Enate Agile | ≈ 09:30–10:50 |
| `05-ado-pat-scopes.png` | ADO New Token panel — Work Items → Read & write | ≈ 10:55–12:25 |
| `06-connector-permissions.png` | Claude → Customize connectors — ADO Enate Internal tool approvals | ≈ 17:40–20:00 |
| `07-init-repo.png` | `/init-repo` org/project prompt + generated `.factory.yml` | ≈ 20:00–23:30 |

## ⚠️ Redact secrets before committing

Phases 3 and 5 generate live tokens, and the token-generation screens appear in the recording.
**Capture the permission/scope screen *before* the token value is revealed**, or blur/black-out
any visible token, PAT, org secret, or email before saving the image here. CI runs a gitleaks
scan, but that won't catch a token baked into a PNG — check every frame by eye.

## Capture tips

- Grab at a consistent width (e.g. 1440px) so the images sit uniformly in the doc.
- Crop to the relevant panel — full-desktop screenshots are hard to read inline.
- PNG for UI (crisp text); keep each file reasonably small.
