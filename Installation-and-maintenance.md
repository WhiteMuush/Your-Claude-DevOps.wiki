# Installation and maintenance

## What install.sh does, step by step

```bash
git clone https://github.com/WhiteMuush/Your-Claude-DevOps.git
cd Your-Claude-DevOps
bash install.sh
```

The installer is a **guided wizard**. It explains what each step is for, and it never replaces a file without asking. In order, it:

1. Shows the 5 steps it is about to run, and what it never touches: credentials, history and existing memory notes
2. Checks that `jq`, `diff` and `cmp` are present, and stops before writing anything when one is missing
3. Asks whether to continue
4. Offers to back up what already exists in `~/.claude` into `~/.claude-backups/<date>-<number>/`
5. **Step 1, `CLAUDE.md`**: installs it when it is missing; when yours differs, asks whether to replace it, keep it, or show the diff first
6. **Step 2, `settings.json`**: same question, plus **merge**, which keeps every value you set and only adds what is missing
7. **Step 3, skills**: installs the missing ones, lists the ones that differ, and asks once for the whole group (replace all, keep all, or one by one); skills you added yourself are left alone
8. **Step 4, hooks and memory**: hooks are handled like skills; the memory templates are only copied when absent, so a note that already exists is never replaced
9. **Step 5, herdr**: optional, asked at the end, see the README
10. Prints a summary: what was installed, replaced, merged, kept or left unchanged, and where the backup is

Why ask instead of copying? Because the people who install this most often already have a configuration. A plain copy would silently replace their `CLAUDE.md` and `settings.json`, losing their permissions, their auto mode rules and their plugins. Asking, with a backup first, makes the install safe to run on any machine, not only a fresh one.

The installer is idempotent: a second run changes nothing and reports every item as up to date.

`bash install.sh --yes` runs without questions, for scripts or for running it from inside Claude Code. It takes the safe answer everywhere: back up, install what is missing, keep every file that already exists, skip herdr. Add `--herdr` to install herdr too.

It stops short of one thing. The `i-have-adhd` plugin is declared in `settings.json`, with its marketplace, so Claude Code fetches it at the next launch. When that does not happen, install it by hand:

```
/plugin marketplace add ayghri/i-have-adhd
/plugin install i-have-adhd
```

## Undoing an install with restore.sh

```bash
bash restore.sh
```

`restore.sh` puts `~/.claude` back **exactly** as it was in one of the backups. In order, it:

1. Lists the backups, newest first, with their date and what they contain
2. Shows what will change: what will be put back, and what will be removed because it did not exist at that date (for example the skills the install added, or the herdr line in `~/.zshrc`)
3. Asks for confirmation, with no as the default, because a restore deletes things
4. Backs up the current configuration first, so the restore itself can be undone by running `restore.sh` again and picking choice 1
5. Restores

It knows what to remove thanks to the `backup.info` file the installer writes into each backup: the date, the reason for the backup, and whether `~/.zshrc` loaded the herdr wrapper at that time.

Two things are left alone on purpose. **Memory notes**, because Claude may have written real notes since the install, and deleting them would lose work. **The herdr program**, because it is software, not configuration; only the line added to `~/.zshrc` is reverted.

## Testing the installer

```bash
bash tests/install_test.sh
bash tests/restore_test.sh
```

Both run the scripts in throwaway home folders, so your real `~/.claude` is never touched. They are plain Bash, with no test framework to install, and cover a fresh install, a second run, keep, replace, diff, merge, invalid JSON, the skills group, memory protection, cancelling, `--yes`, colors, and a full install then restore then undo.

## Installing through Claude itself

`INSTALL.md` carries a prompt to paste into Claude Code, which walks the installation and checks it. One detail in it is deliberate: the installer writes into `~/.claude/` and asks questions, so Claude does not run it. The prompt tells Claude to send you to a separate terminal for `bash install.sh`, or to hand you `! bash install.sh --yes` if you prefer to stay in the session. That is the right behaviour, not a limitation to work around.

## Checking that the installation took

1. `~/.claude/CLAUDE.md` exists
2. `ls ~/.claude/skills | wc -l` answers at least 32 (more if you have skills of your own)
3. `~/.claude/projects/<key>/memory/MEMORY.md` exists
4. The plugin is active, which `/plugin` will confirm

## Customising after install

The configuration is generic on purpose, which means it is also **incomplete on purpose**. `CLAUDE.md` describes a profile and a set of preferences that are unlikely to match yours exactly. Rewrite the profile section, and the answer format section, before deciding the configuration does not suit you.

Two things worth reviewing before you trust the defaults:

- **The permissions.** The `deny` list blocks `gh repo delete`, `gh repo edit` and force pushes. That last pair is uncontroversial; `gh repo edit` is broader than it looks, since it also covers changing repository visibility. Drop it from the list when that gets in your way.
- **`defaultMode: auto`.** Comfortable, and only reasonable because the deny list exists. Tighten it if you work on something where a mistaken command is expensive.

## Maintenance

The part that ages is the **DevOps skills that pin versions**, the technology guides. They pin versions and call out deprecations, which is exactly what makes them useful and exactly what makes them go stale. When a provider ships a major version, the skill that names the old one is now actively misleading, because it will be trusted over the training knowledge it was written to override.

There is no automation for this. The practical rhythm is to fix a skill the moment you hit a divergence in real work, rather than auditing them on a schedule.

The **method skills** age far more slowly. They are adapted from [obra/superpowers](https://github.com/obra/superpowers), so pulling upstream occasionally is the way to refresh them.

## Credits

This configuration assembles other people's work, credited in the repository README: the DevOps skills from [khalilbenaz/claude-skills-collection](https://github.com/khalilbenaz/claude-skills-collection), the method skills from [obra/superpowers](https://github.com/obra/superpowers), and the output shaping plugin from [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd).
