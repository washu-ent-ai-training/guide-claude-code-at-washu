<p align="center"><sub>Washington University in St. Louis</sub></p>

<h1 align="center">Claude Code at WashU</h1>

<p align="center">
  <b>A practical guide for developers, research software engineers, and researchers who code</b><br>
  WashU IT Enterprise AI
</p>

> [!WARNING]
> **DRAFT.** This guide is still being reviewed and may change. It summarizes good practice and doesn't replace
> WashU policy or your agreements. If anything here conflicts with policy, policy wins.

> [!IMPORTANT]
> **Personal accounts aren't covered, even with a @wustl.edu email.** An account you sign up for yourself isn't
> protected by any WashU agreement. Use only the **WashU-managed workspace** you reach through WashU sign-in, and
> remember that only specific tools and APIs are approved for PHI. Check **[ai.wustl.edu](https://ai.wustl.edu/)**.

---

## In one minute

[Claude Code](https://docs.claude.com/en/docs/claude-code/overview) is an AI coding agent that reads your files, runs
commands, and writes code on your computer. At WashU, sign in to the **WashU-managed Claude workspace** through WashU sign-in, not a personal account.

- **Your working folder is your data boundary.** Whatever Claude Code reads is sent to the model to generate a response.
- **Never put PHI in Claude Code.** Check [ai.wustl.edu](https://ai.wustl.edu/) for the tools approved for protected health information.
- **Use the minimum data needed, and delete sessions when you're done.**
- **You're accountable for the code.** Read it, test it, and don't run what you don't understand.

## Your working folder is your data boundary

Everything Claude Code reads, including command output and logs, is sent to the model and saved in your local
session history. Start it **in the project folder, never your home directory**, and keep secrets and regulated data
out of that folder.

```
my-project/
├── src/               ✓ read and edit
├── docs/              ✓ documentation
├── tests/fixtures/    ✓ synthetic test data only
├── .env               ✗ block with a deny rule
└── data/patients/     ✗ never PHI
~/.ssh   ~/.aws        ✗ block anyway
```

Add deny rules as a backstop. Copy [`templates/.claude/settings.json`](templates/.claude/settings.json) into your
project:

```json
{ "permissions": { "deny": [
  "Read(./.env)", "Read(./.env.*)", "Read(./secrets/**)",
  "Read(~/.ssh/**)", "Read(~/.aws/**)" ] } }
```

Deny rules block Claude Code's file tools and common shell reads, but not every possible route. **Keeping sensitive
files out of the folder comes first.**

## What can go in

| ✅ Generally fine | ⛔ Keep out |
|---|---|
| Source code and documentation | **PHI**, including in datasets, logs, and extracts |
| Research code, methods, and non-PHI data | **Secrets:** `.env` files, keys, tokens, certificates |
| Synthetic or properly de-identified test data | **Controlled or export-restricted** code and data |
| FERPA records in the course of your work, using the minimum needed (prefer test data) | **Restricted datasets** whose data use agreement, IRB protocol, or sponsor bars cloud processing |

## Set up your guardrails

- **Review commands before you approve them.** Use allow rules for routine, read-only commands instead of approving everything.
- **Be careful with bypass mode.** `--dangerously-skip-permissions` runs every command without asking. Use it only in a throwaway sandbox with no real credentials.
- **Use the WashU-managed account.** No personal accounts or personal API keys for WashU work. Run `/status` and confirm it shows WashU's organization, not just your email. A personal Claude account, even one created with your @wustl.edu email, isn't covered by WashU's agreements.
- **Know what a session can reach.** Keep repositories in WashU-managed places, and check for mounted drives, cloud credentials, and shared folders before you start.

## Code and input you didn't write

| Review before you run or merge | Check every dependency | Treat outside input as untrusted |
|---|---|---|
| You're accountable for generated code. Read it, test it, and keep unreviewed code out of production. | Confirm a suggested package exists, is maintained, and has a suitable license. AI tools can suggest names that don't exist, and attackers register look-alikes. | A `CLAUDE.md` in a cloned repo, a web page, or tool output can carry instructions. Read instruction files you didn't write, and use only MCP servers and plugins WashU has enabled. |

## Two data habits

- **Use the minimum data needed.** Give the tool only the files, rows, and fields the task requires, especially for anything you want to protect. Smaller is safer, and usually gives better answers.
- **Delete chats and sessions when you're done.** Don't keep conversations or transcripts with sensitive context longer than you need them.

## Where your session data lives

- **On your computer.** Session transcripts are stored in plain text under `~/.claude/projects/`, including what Claude read. They're deleted after 30 days by default; set `cleanupPeriodDays` in your settings to shorten that, and delete a project's sessions yourself when the work is done.
- **Feedback commands send your session.** `/feedback` and `/bug` send the transcript, code included, to Anthropic. Skip them on sensitive work.
- **Shared and research computing.** Follow the cluster's rules for where agents may run. Never run Claude Code with elevated privileges, and keep your credentials out of shared environments.

## Make Claude Code follow your conventions

Claude Code isn't retrained on your corrections. Put project conventions in a `CLAUDE.md` file at the project root so
every session starts with them. [`templates/CLAUDE.md`](templates/CLAUDE.md) is a starting point.

**Using more than one AI coding tool? Recommended: keep shared rules in `AGENTS.md`.** `CLAUDE.md` is Claude Code's
native file. `AGENTS.md` is the shared standard that Codex, GitHub Copilot, and other agents read. Put your
project's rules in `AGENTS.md`, and make `CLAUDE.md` import it, adding anything only Claude needs:

```markdown
@AGENTS.md

## Claude Code only
- Use plan mode for changes that touch more than one module.
```

Claude Code reads `AGENTS.md` on its own only when there's no `CLAUDE.md`, so the import keeps both working. See the
[AGENTS.md guide](https://github.com/washu-ent-ai-training/guide-agents-md).

## Templates in this repository

| File | What it does |
|---|---|
| [`templates/.claude/settings.json`](templates/.claude/settings.json) | Deny rules for secrets and credentials, a few safe allow rules, and shorter transcript retention |
| [`templates/CLAUDE.md`](templates/CLAUDE.md) | A starter set of project instructions: how to work, data rules, and what not to do |

## Common questions

**Can I use Claude Code with patient data?**
No. Check [ai.wustl.edu](https://ai.wustl.edu/) for the tools approved for PHI. If a project needs PHI in an application or pipeline, talk to WashU IT before you build.

**Claude declines legitimate life sciences work. What can I do?**
Ask WashU IT about Anthropic's Life Sciences Verification Program.

**Can I develop against student data?**
Yes, in the course of your work. Use the minimum data needed, and use synthetic or de-identified records for development and testing wherever you can.

**Can I use my own API key or a personal account?**
Not for WashU work. Use the WashU-managed Claude account. A personal account isn't covered, even if it uses your @wustl.edu email.

**Does Claude Code learn from my corrections?**
No. Put your conventions in `CLAUDE.md` (or in `AGENTS.md`, imported from `CLAUDE.md`, if you also use other agents).

## Learn more

- [Claude Code documentation](https://docs.claude.com/en/docs/claude-code/overview)
- [Claude Code settings and permissions](https://docs.claude.com/en/docs/claude-code/settings)
- For current approvals and access, see [ai.wustl.edu](https://ai.wustl.edu/), or contact WashU IT.

---

<p align="center"><sub><b>DRAFT</b> · WashU IT Enterprise AI · Washington University in St. Louis<br>
This guide summarizes good practice. WashU policy and your agreements govern. For WashU internal use; see <a href="LICENSE">LICENSE</a>.</sub></p>
