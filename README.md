# AI Automation Skills

Ten shareable Claude Code and Codex skills for running a practical daily AI
automation loop: prioritize, automate, publish, and reflect.

## Included Skills

1. `daily-prioritizer` - rank the day across calendar, notes, messages, tasks,
   meetings, and recent agent work.
2. `what-i-promised` - extract first-person commitments from recent
   communications and route them into next actions.
3. `email-inbox-cleanup` - review unread Gmail, archive low-value noise, and
   leave important messages visible.
4. `reddit-search` - find useful Reddit threads and turn them into research or
   reply opportunities.
5. `summarize-podcasts` - collect recent podcast episodes and summarize the
   useful takeaways.
6. `personal-finance-review` - review recent spending and flag ambiguous or
   high-leverage budget decisions.
7. `linkedin` - work through LinkedIn tasks such as checking messages,
   preparing replies, and drafting posts.
8. `release-notes` - review recent commits and prepare custom updates for each
   affected audience.
9. `add-cf-skills` - sanitize and publish reusable skills into a public skills
   library.
10. `daily-chronicle` - build a chronological day timeline from messages,
   meetings, calendar, email, and agent work.

## Install Manually

Clone the repo:

```bash
git clone https://github.com/travisseh/ai-automation-skills.git
cd ai-automation-skills
```

Install for Claude Code:

```bash
mkdir -p ~/.claude/skills
cp -R skills/* ~/.claude/skills/
```

Install for Codex:

```bash
mkdir -p ~/.codex/skills
cp -R skills/* ~/.codex/skills/
```

Restart Claude Code or Codex after copying the folders.

## Copy-Paste Setup Prompt

Give this to Codex or Claude Code:

```text
Install the AI automation skills from https://github.com/travisseh/ai-automation-skills.

Steps:
1. Clone the repo to a temporary folder.
2. Copy every folder under `skills/` into my local skills directory:
   - Claude Code: `~/.claude/skills`
   - Codex: `~/.codex/skills`
3. Preserve each skill folder exactly, including `SKILL.md`, `scripts/`,
   `agents/`, and other supporting files.
4. Do not overwrite an existing skill without first showing me the conflicting
   folder names and asking for confirmation.
5. After copying, list the installed skill names and tell me to restart the
   agent app if needed.
```

## Notes

These skills are sanitized templates. Before running them as real unattended
automations, update account nicknames, local CLI paths, Notion database names,
timezone, notification channels, and any repo-specific references for your own
environment.

## License

MIT.

