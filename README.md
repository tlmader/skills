# skills

Personal collection of agent skills for Claude Code, Grok, and Codex.

## Install

### Claude Code

In Claude Code, add this repository as a plugin marketplace and install the
`household` plugin, which carries every skill below:

```text
/plugin marketplace add tlmader/skills
/plugin install household@tlmader-skills
```

The marketplace also re-exports the `work` plugin from
[patinaproject/skills](https://github.com/patinaproject/skills), always at
its latest default branch, so one marketplace covers both:

```text
/plugin install work@tlmader-skills
```

### Grok Build

Grok Build reads Claude Code marketplaces, so the same repository works:

```sh
grok plugin marketplace add tlmader/skills
grok plugin install household@skills
grok plugin install work@skills
```

Grok names the marketplace after the repository (`skills`), not the manifest.

### Cursor and Grok Bot

Cursor installs plugins from a team marketplace (Cursor Teams and Enterprise
plans), and Grok Bot uses the same marketplace. An admin adds it under
**Dashboard → Plugins & MCPs → Team Marketplaces → Add Marketplace → Import
from Repo** with `https://github.com/tlmader/skills`. Both `household` and
`work` then appear in Cursor, and in Grok Bot under **Connect apps**. Turn on
**Enable Auto Refresh** to pick up changes as they merge.

Cursor marketplaces list only plugins stored in their own repository, so
`plugins/work` is a copy of upstream's Work plugin. A daily workflow refreshes
it with `scripts/sync-work-plugin.sh` and opens one pull request when upstream
changed, reusing a single open tracking issue for that refresh. Opening the
pull request needs the repository setting **Allow GitHub Actions to create and
approve pull requests** under **Settings → Actions → General → Workflow
permissions**. Until that is enabled, the workflow leaves the `sync-work`
branch pushed and records the setting on the tracking issue.

Without a team marketplace, ask a Bot to save a skill from its `SKILL.md`, for
example: "Save
`https://github.com/tlmader/skills/blob/main/plugins/household/skills/find-savings/SKILL.md`
as a skill called find-savings."

### Codex

```sh
codex plugin marketplace add tlmader/skills
codex plugin add household@tlmader-skills
codex plugin add work@tlmader-skills
```

Codex installs `work` straight from patinaproject/skills, like Claude Code.

### Other agents

Or install individual skills for any agent with the
[skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills@latest add tlmader/skills --skill <name>
```

Run `npx skills@latest add tlmader/skills` without `--skill` to choose skills
interactively.

## Skills

Each skill lives in `plugins/household/skills/<name>/SKILL.md` and lists the connectors it needs
and the settings you can give it.

| Skill | What it does | Needs |
| --- | --- | --- |
| [`ynab-categorization`](plugins/household/skills/ynab-categorization/SKILL.md) | Categorize unapproved YNAB transactions without approving them, learning from your corrections in `Agents/YNAB categorization` | YNAB, cloud storage; `using-ynab` for writes |
| [`using-ynab`](plugins/household/skills/using-ynab/SKILL.md) | Update, split, or delete YNAB transactions through the official API | YNAB |
| [`find-savings`](plugins/household/skills/find-savings/SKILL.md) | Find and track ranked savings on bills, subscriptions, and spending | Transaction data, web |
| [`free-game-findings`](plugins/household/skills/free-game-findings/SKILL.md) | Find and claim free-to-keep game giveaways | Web, browser |
| [`cloud-storage-organization`](plugins/household/skills/cloud-storage-organization/SKILL.md) | File loose files in cloud storage under rules learned from your corrections in `Agents/Cloud storage organization` | Cloud storage |
| [`uploading-journal-photos`](plugins/household/skills/uploading-journal-photos/SKILL.md) | Upload a journal entry's photos into its Drive Photos folder under dated filenames | Google Drive, Google Sheets |
| [`photo-journaling`](plugins/household/skills/photo-journaling/SKILL.md) | Turn a journal into Apple Photos folders and dated albums, with the entry text as the first photo's caption | Apple Photos on a Mac |
| [`setup-journal-project`](plugins/household/skills/setup-journal-project/SKILL.md) | Set up a Google Drive journal and the instructions that keep it | Google Drive, Google Sheets, `uploading-journal-photos` |
| [`setup-wayfinder-project`](plugins/household/skills/setup-wayfinder-project/SKILL.md) | Point a household project at the shared Drive Markdown issue tracker | Google Drive, [mattpocock/skills](https://github.com/mattpocock/skills) |

`setup-journal-project` and `setup-wayfinder-project` run only when you invoke
them by name.

## Conventions

- Commits and PR titles use `type: #N short description`, with no scope. The
  `commit-msg` hook enforces this with commitlint.
- Markdown is linted with `markdownlint-cli2` on commit and in CI.
- Pull requests are squash-merged and must close at least one GitHub issue.
- Project-local third-party skills are committed under `.agents/skills/` and
  locked in `skills-lock.json`.

## Development

```sh
pnpm install
pnpm lint:md
```

See [`AGENTS.md`](./AGENTS.md) for the full workflow,
[`CONTRIBUTING.md`](./CONTRIBUTING.md) for contribution rules, and
[`docs/file-structure.md`](./docs/file-structure.md) for the repository
layout.

## License

[MIT](./LICENSE)
