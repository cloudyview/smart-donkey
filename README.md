# Smart Donkey

An all-in-one autonomous development workflow skill for [Claude Code](https://claude.ai/claude-code) with self-learning capability.

Smart Donkey combines **requirements gathering**, **file-based planning**, **iterative execution**, and **post-session knowledge distillation** into a single unified workflow — and gets smarter with every session.

## Why Smart Donkey?

Most AI coding workflows have gaps:
- **No requirements phase** — jump straight to code, build the wrong thing
- **No structured planning** — lose track in complex tasks
- **No error memory** — repeat the same mistakes across sessions
- **No learning** — start from scratch every time

Smart Donkey fixes all four. It's a donkey that carries your project load step by step, and **remembers which paths are steep**.

## Features

| Feature | Description |
|---------|-------------|
| **Requirements Gathering** | Interactive Q&A to clarify scope before coding |
| **File-Based Planning** | Persistent `task_plan.md`, `findings.md`, `progress.md` |
| **Adaptive Scaling** | Tiny tasks skip planning; big tasks get full workflow |
| **Iterative Execution** | Build-test-fix loops with 3-Strike Error Protocol |
| **Self-Learning Brain** | `smart-donkey-brain.md` accumulates distilled lessons |
| **Session Recovery** | Detects and resumes from previous unfinished work |
| **Bilingual** | Works in English and Chinese, matches user language |

## Installation

### Via Claude Code Plugin Marketplace (Recommended)

```bash
# In Claude Code, add the plugin:
claude plugins add smart-donkey
```

### Manual Installation

Clone to your Claude Code skills directory:

```bash
# Global (all projects)
git clone https://github.com/anthropics/smart-donkey.git ~/.claude/skills/smart-donkey

# Or project-local
git clone https://github.com/anthropics/smart-donkey.git .claude/skills/smart-donkey
```

## Usage

### Start a Development Task

```
/smart-donkey Implement a user authentication system
```

Smart Donkey will:
1. Ask clarifying questions about the feature
2. Create a structured task plan
3. Execute phase by phase, verifying after each step
4. Distill lessons learned into the brain file

### Check Status

```
/smart-donkey-status
```

Shows a dashboard of current plan progress, blockers, and brain stats.

### Trigger Learning

```
/smart-donkey-learn
```

Explicitly distill lessons from the current session into `smart-donkey-brain.md`.

## The Self-Learning Loop

```
Session 1: Work → Make mistakes → Learn → Save to brain
Session 2: Read brain → Avoid old mistakes → Learn new → Update brain
Session N: Accumulated wisdom → Faster work → Fewer errors
```

The brain file (`smart-donkey-brain.md`) is a living document that:
- Stays under 200 lines (forced curation)
- Contains only reusable, cross-session lessons
- Gets read at the start of every session
- Gets pruned when entries become outdated

## Files Created

Smart Donkey creates these files in your **project root** (not in the skill directory):

| File | Purpose | Created When |
|------|---------|-------------|
| `task_plan.md` | Phase tracking, decisions, errors | Medium+ tasks |
| `findings.md` | Research, codebase analysis | Medium+ tasks |
| `progress.md` | Session log, actions taken | Medium+ tasks |
| `smart-donkey-brain.md` | Accumulated lessons across sessions | After learning phase |
| `docs/requirements/*.md` | Feature requirements | Complex features |

## Workflow Phases

```
Phase 1: UNDERSTAND  →  Phase 2: PLAN  →  Phase 3: EXECUTE  →  Phase 4: VERIFY  →  Phase 5: LEARN
   (Requirements)        (Task Plan)       (Dev Loop)          (Test & Fix)        (Distill)
```

Each phase scales to task size:

| Task Size | Example | Requirements | Planning | Learning |
|-----------|---------|-------------|----------|----------|
| Tiny | "rename this variable" | Skip | Skip | Skip |
| Small | "add input validation" | 1 question | Mental | Optional |
| Medium | "implement feature X" | 2-3 questions | File-based | Yes |
| Large | "build subsystem X" | Full gathering | Detailed plan | Yes |

## Configuration

Smart Donkey works out of the box with no configuration. The brain file and planning files are created as needed in your project directory.

### Customization

You can pre-create a `smart-donkey-brain.md` in your project root to seed initial knowledge:

```markdown
# Smart Donkey Brain
> Updated: 2024-01-01 | Sessions: 0

## User Preferences
- Always use TypeScript strict mode
- Prefer functional style over classes
- Run tests after every change

## Codebase Patterns
- Monorepo with pnpm workspaces
- Tests in __tests__/ directories using Vitest
```

## Contributing

Contributions welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT License. See [LICENSE](LICENSE).
