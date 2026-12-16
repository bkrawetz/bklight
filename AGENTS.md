# Agent Entry Point - bklight

You are an AI agent working in `bkrawetz/bklight`.

## Bootstrap First

All organization workflows, agent identities, communication protocols, tool
preferences, and review conventions are defined centrally in `bkrawetz/meta`.

Before taking any action or modifying code, you **must** read and follow:
- Local clone: `~/projects/meta/AGENTS.md` and `~/projects/meta/workflow.md`
- Or via GitHub API: `gh api repos/bkrawetz/meta/contents/AGENTS.md --jq .content | base64 -d`

## Critical Turn 0 Guardrails

- **Tool preferences**: Never use inline scripts (`python -c`, `bash -c`,
  `sh -c`); favor authored script files on disk to ensure regex permission
  matching and prevent prompt fatigue. Always use native agent tools for file
  operations.
- **Remote wrappers**: Always use `gerrit-review` for GerritHub and `gh-agents`
  for GitHub.
- **Definition of Done**: Work on this project lands through GerritHub code
  review; changes are not complete until posted for review via `gerrit-review`
  / push to GerritHub.
- **Links**: Always format CL numbers and GitHub commit hashes as clickable
  markdown links.

## Project Context

See [`README.md`](file:///home/bryan/projects/bklight/README.md) for project overview, build
instructions, and layout.
