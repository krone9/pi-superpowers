# pi-superpowers — Reference

Living reference for the `pi-superpowers` package: what's in it, how it's wired up, how to edit it, and how to keep installs in sync.

Repo: <https://github.com/krone9/pi-superpowers>
Local source: `H:\Projects\pi-superpowers\`

---

## What's in the package

27 skills total, split into two groups.

### Process / discipline (9 — written for this package)

| Skill | Triggers when… |
|---|---|
| `using-superpowers` | Bootstrap — nudges the model to check skills before responding |
| `brainstorming` | Vague or open-ended requests, new features, design decisions |
| `writing-plans` | Multi-step or multi-file changes |
| `test-driven-development` | Adding testable behavior |
| `systematic-debugging` | Bugs, regressions, unexpected output |
| `verification-before-completion` | Before claiming "done" / "fixed" / "shipped" |
| `using-git-worktrees` | Risky/experimental branches that should stay isolated |
| `dispatching-parallel-agents` | 2+ independent sub-tasks that can run concurrently |
| `writing-skills` | Authoring or revising a skill |

### Workflow (18 — ported from `~/.claude/skills/`)

`audit-structure`, `brief`, `changes`, `commit`, `debt`, `dependencies`, `log`, `nextsteps`, `optimise`, `restart`, `review`, `rollback`, `rules`, `scaffold`, `security`, `staging`, `status`, `wrapup`

Pi auto-picks based on the description. No slash-commands required, but you can force any with `/skill:<name>`.

---

## Layout

```
H:\Projects\pi-superpowers\
├── package.json          # pi-package manifest (declares ./skills)
├── README.md             # public-facing intro + install
├── LICENSE               # MIT
├── docs/REFERENCE.md     # this file
└── skills/
    └── <skill-name>/SKILL.md   # one folder per skill, name must match folder
```

Each `SKILL.md` has YAML frontmatter (`name`, `description`) followed by markdown instructions. Spec: <https://agentskills.io/specification>.

---

## Install (for anyone)

```bash
# Latest from main
pi install git:github.com/krone9/pi-superpowers

# Pinned to a tag (recommended once tags exist)
pi install git:github.com/krone9/pi-superpowers@v0.1.0
```

Add `-l` to install into a project's `.pi/settings.json` instead of the global `~/.pi/agent/settings.json`.

Verify:

```bash
pi list
```

Restart any running pi session to pick up newly-installed skills.

---

## Editing skills

Edit the SKILL.md files in `H:\Projects\pi-superpowers\skills\<skill>\SKILL.md`. Frontmatter rules:

- `name` must match the parent folder name exactly.
- `name` is lowercase, a–z / 0–9 / hyphens only, max 64 chars.
- `description` is the only thing always in pi's context — make it specific about *when* to use the skill. Max 1024 chars.

After editing locally, the *local* source is not what pi loads (we installed from git). To get edits into pi:

1. Commit and push to GitHub:
   ```bash
   cd H:\Projects\pi-superpowers
   git add skills/<skill>/SKILL.md
   git commit -m "Update <skill>: <reason>"
   git push
   ```
2. Pull the new version into pi's clone:
   ```bash
   pi update git:github.com/krone9/pi-superpowers
   ```
3. Restart any running pi session (or `/reload`).

### Iterating faster (local install)

If you're actively rewriting skills and don't want to push for every change, swap to a local-path install:

```bash
pi remove git:github.com/krone9/pi-superpowers
pi install H:\Projects\pi-superpowers
```

Now pi loads directly from the source folder — edits show up on the next pi restart with no push/pull cycle. Switch back when you're stable:

```bash
pi remove H:\Projects\pi-superpowers
pi install git:github.com/krone9/pi-superpowers
```

---

## Re-pulling / updating

```bash
# Update just this package
pi update git:github.com/krone9/pi-superpowers

# Update all installed packages (skips pinned @ref versions)
pi update --extensions

# Update pi itself
pi update --self
```

Pi clones live at `~/.pi/agent/git/github.com/krone9/pi-superpowers/`. Don't edit there — those are throwaway working copies.

---

## Releasing a tagged version

```bash
cd H:\Projects\pi-superpowers
# bump version in package.json first
git add package.json
git commit -m "Release v0.1.1"
git tag v0.1.1
git push && git push --tags
```

Users then pin with `pi install git:github.com/krone9/pi-superpowers@v0.1.1`.

---

## Adding a new skill

1. `mkdir skills\<new-skill>` (lowercase + hyphens, no spaces).
2. Create `skills\<new-skill>\SKILL.md`:
   ```markdown
   ---
   name: <new-skill>
   description: <one sentence saying what + when>
   ---

   # <Title>

   ## Trigger
   Use when …

   ## Process
   1. …

   ## Anti-patterns
   - …
   ```
3. Commit, push, `pi update`, restart pi.
4. The `writing-skills` skill in this package covers structure and quality bar in more depth.

---

## Removing the package

```bash
pi remove git:github.com/krone9/pi-superpowers
# or, if currently installed from local path:
pi remove H:\Projects\pi-superpowers
```

This only edits `~/.pi/agent/settings.json`. The cloned copy under `~/.pi/agent/git/` is left on disk — safe to delete by hand.

---

## Caveat on enforcement

The `using-superpowers` bootstrap is *prompt persuasion*, not a tool the model is trained on. Strong models (Claude Opus/Sonnet, GPT-4-class, Gemini Pro) follow it reliably; smaller models may skip the skill check. The skills themselves still work — only the always-check-first nudge depends on model strength.
