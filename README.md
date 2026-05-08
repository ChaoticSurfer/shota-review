# shota-review

A Claude Code skill that runs **10 parallel code reviewers** over a diff:

1. **Anders Hejlsberg** — type safety & TypeScript design
2. **Sandi Metz** — code clarity & design
3. **Ryan Dahl** — backend architecture & async patterns
4. **Linus Torvalds** — simplicity & unnecessary complexity
5. **Lea Verou** — frontend & UI patterns
6. **Security Reviewer** — injection, authz, secrets, CORS
7. **Claude** — fresh holistic pass
8. **Adversarial Claude** — break-the-code mode
9. **Codex** — independent OpenAI review
10. **Adversarial Codex** — break-the-code (OpenAI)

All reviewers run concurrently and the skill aggregates their findings into a single
summary sorted by severity, with duplicates noted across reviewers.

## Installation

The skill is a single `SKILL.md` file. Drop it into Claude Code's skills directory.

### User-level install (available in every project)

```bash
mkdir -p ~/.claude/skills/shota-review
curl -fsSL https://raw.githubusercontent.com/ChaoticSurfer/shota-review/main/SKILL.md \
  -o ~/.claude/skills/shota-review/SKILL.md
```

Or clone:

```bash
git clone https://github.com/ChaoticSurfer/shota-review.git ~/.claude/skills/shota-review
```

### Project-level install (only this repo)

```bash
mkdir -p .claude/skills/shota-review
curl -fsSL https://raw.githubusercontent.com/ChaoticSurfer/shota-review/main/SKILL.md \
  -o .claude/skills/shota-review/SKILL.md
```

Restart Claude Code (or start a new session) and the skill will be picked up.

## Requirements

- **Claude Code** — the CLI/IDE harness that loads skills from `~/.claude/skills/`.
- **`git`** — used to compute the diff being reviewed.
- **`codex` CLI** *(optional)* — needed for reviewers 9 and 10. If absent, those two
  reviewers report `PASS` with a skip note and the other 8 still run. Install per
  the [OpenAI Codex CLI docs](https://github.com/openai/codex).
- **`coding-standards.md`** *(optional)* — if present at the project root, every
  reviewer checks compliance against it.
- **`CLAUDE.md`** *(optional)* — project conventions and architecture; loaded as
  additional context for each reviewer.

## Usage

In Claude Code, invoke the skill by name:

```
/shota-review                 # review all uncommitted changes (staged + unstaged)
/shota-review 3               # review the last 3 commits (git diff HEAD~3)
/shota-review src/foo.ts      # review specific files
/shota-review src/**/*.tsx    # review by glob
```

If no arguments are passed and there are no uncommitted changes, the skill falls
back to reviewing the last commit (`git diff HEAD~1`).

## Output

Each reviewer returns:

```
### [Reviewer Name] — [Focus Area]

**Verdict**: PASS | ISSUES FOUND | NEEDS REWORK

**Issues** (if any):
- [severity: critical/warning/nit] file:line — description

**Praise** (if any):
- ...
```

The aggregator then produces:

```
## Code Review Summary

**Overall**: PASS | ISSUES FOUND | NEEDS REWORK
**Files reviewed**: N
**Issues**: X critical, Y warnings, Z nits

### Critical Issues (must fix)
### Warnings (should fix)
### Nits (optional)
### Praise
```

Issues flagged by multiple reviewers are deduplicated and noted — convergence
between a persona and an adversarial reviewer (or between Claude and Codex) is a
strong signal.

## License

MIT
