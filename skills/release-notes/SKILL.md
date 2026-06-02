---
name: release-notes
description: Review recent commits and prepare custom release notes or update posts for each affected audience. Use when the user asks for release notes, changelog copy, launch notes, stakeholder updates, customer-facing summaries, internal posts, or a digest of what changed in a repo.
---

# Release Notes

## Purpose

Turn recent product or repo changes into useful release communication. Inspect
the actual commits and diff, identify what changed, decide which audiences are
affected, and draft concise updates for each group.

## Inputs

Ask for or infer:

- repo path
- commit range, branch, PR, tag, or date window
- audiences to notify
- whether the output is customer-facing, internal, or both
- any channels that need special formatting, such as Slack, email, changelog,
  LinkedIn, docs, or app notification copy

If the user does not provide a range, inspect the current branch and recent
commits before choosing a reasonable window.

## Workflow

1. Inspect repo state:

   ```bash
   git status --short
   git branch --show-current
   git log --oneline --decorate -20
   ```

2. Identify the commit range:

   ```bash
   git diff --stat <base>..<head>
   git diff --name-only <base>..<head>
   git log --oneline <base>..<head>
   ```

3. Read the relevant files and diffs. Do not rely on commit messages alone.

4. Classify changes:

   - user-visible product changes
   - bug fixes
   - admin, internal, or workflow changes
   - docs/content changes
   - analytics, infrastructure, or observability changes
   - risky or partial changes that should not be announced yet

5. Map affected audiences:

   - customers or end users
   - support/customer success
   - sales/marketing
   - engineering/product/design
   - leadership
   - partners or implementation teams

6. Draft audience-specific updates. Keep each update scoped to what that
   audience needs to know and what action, if any, they should take.

## Output Shape

Use this structure by default:

```markdown
## Release Notes

### Customer-Facing
- [Plain-language change]
- [Why it matters]

### Internal
- [Operational detail]
- [Support/sales talking point]

### Engineering Notes
- [Implementation or rollout note]
- [Known limitations or follow-up]

### Do Not Announce Yet
- [Change that is merged but not ready to message]
```

For Slack or email, write copy that can be pasted directly.

## Guardrails

- Do not announce work that is unmerged, behind a flag, broken in tests, or only
  partially implemented unless the user asks for an internal WIP update.
- Do not expose internal file paths, secrets, customer data, issue links, or
  private branch names in customer-facing copy.
- If the diff includes production-impacting changes, call out rollout, support,
  and rollback considerations separately.
- If tests failed or were not run, state that before drafting confident release
  language.

