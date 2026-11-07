# Agent skills

Canonical engineering-skill conventions and the cross-repo dependency map live in
`tts_core/teamtools_documentation/docs/agents/`. This repo holds only the
per-repo instance data a skill needs locally.

- **Issue tracker:** GitHub Issues at `github.com/NASA-JPL-Teamtools-Studio/tts_dictionary_interface`
  (host `github.com`, `-R NASA-JPL-Teamtools-Studio/tts_dictionary_interface`).
  *If a skill needs more, see `teamtools_documentation/docs/agents/issue-tracker-github-ghe.md`.*
- **Adapts:** `unknown`
- **Triage labels:** default vocabulary (see `teamtools_documentation/docs/agents/triage-labels.md`)
- **Domain context:** repo-specific domain language is in this repo's `CONTEXT.md`.
- **Ownership:** public

## Repository skills

- `dictionary-interface-bootstrap`: User-invoked workflow for building an
  AMPCS/XML mission dictionary-interface draft from confirmed XML exemplars.
  See `.github/skills/dictionary-interface-bootstrap/SKILL.md`.
