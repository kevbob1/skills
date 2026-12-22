# Skills

Reusable agent skills by [@kevbob1](https://github.com/kevbob1).

## Available skills

### `kb-plugin-sync`

Compare the active Firstup plugin sets in OpenCode and Codex, check version
drift, and reconcile approved changes. OpenCode's active Firstup set is the
default target; Codex-only plugins are reported but not removed automatically.

#### Install for OpenCode and Codex

Both clients discover personal skills from `~/.agents/skills`. Clone this repo
to `~/skills`, then link the skill directory:

```sh
git clone https://github.com/kevbob1/skills.git ~/skills
mkdir -p ~/.agents/skills
ln -s ~/skills/kb-plugin-sync ~/.agents/skills/kb-plugin-sync
```

Then invoke `@kb-plugin-sync` in OpenCode or `$kb-plugin-sync` in Codex. It
compares first and asks before changing either plugin setup.

### `kb-session-recap`

Create a local-time recap of OpenCode and Codex sessions for a date range. The
collector reads local session stores and prints prompts and the last replies so
an agent can summarize outcomes and follow-ups. Live Jira checks are optional
and use whatever Jira integration is configured in the agent environment.

#### Install for OpenCode

```sh
git clone https://github.com/kevbob1/skills.git ~/skills
mkdir -p ~/.config/opencode/skills
cp -R ~/skills/kb-session-recap ~/.config/opencode/skills/
```

Then ask OpenCode to use `kb-session-recap` for the date range you want.

#### Privacy

The collector reads local OpenCode and Codex session stores. Its output can
contain sensitive prompt and response text, local paths, and usage metadata;
review it before sharing. It makes no network requests and does not modify the
source session databases.
