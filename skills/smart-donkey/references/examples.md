# Smart Donkey - Usage Examples

## Example 1: New Feature Development

**User:** "Implement a style fusion engine that merges multiple visual styles"

**Smart Donkey workflow:**

1. **UNDERSTAND** — Asks:
   - "What inputs does the fusion engine take? (preset IDs? custom styles?)"
   - "How should conflicts be resolved when styles disagree? (e.g., warm vs cold palette)"
   - "Should this be an AI-powered fusion or rule-based?"

2. **PLAN** — Creates task_plan.md:
   ```
   Phase 1: Read existing style types and presets
   Phase 2: Design fusion algorithm interface
   Phase 3: Implement rule-based token merging
   Phase 4: Implement AI-powered fusion agent
   Phase 5: Unit tests
   Phase 6: Integration with style constitution
   ```

3. **EXECUTE** — Works through phases, building after each one

4. **VERIFY** — Runs `turbo build` and `vitest run`, ensures 0 regressions

5. **LEARN** — Saves to brain:
   ```
   ## What Works Well
   - Style token deduplication: sort + Set works better than manual loop

   ## Codebase Patterns
   - All agents follow AgentDefinition interface in @donkey/kernel
   - Subsystem communication via EventBus, never direct imports
   ```

---

## Example 2: Bug Fix

**User:** "The build is failing with TS2742 on the project routes"

**Smart Donkey workflow:**

1. **UNDERSTAND** — Task is clear, skip to execution
2. **PLAN** — Mental plan only (small task, no files needed)
3. **EXECUTE** — Read error, diagnose, fix
4. **VERIFY** — Build passes
5. **LEARN** — Saves to brain:
   ```
   ## Debugging Playbook
   - TS2742 in Express routes: caused by pnpm strict hoisting. Fix: add explicit type annotation to router export.
   ```

---

## Example 3: Session Recovery

**Smart Donkey detects existing planning files:**

```
Smart Donkey Status
====================
Task: Style Management Type System
Phase: 3 / 5
Progress: 2 done, 1 active, 2 remaining
Brain: 12 lessons learned
Blockers: none
Next Step: Phase 3 - Implement preset types
```

> "I found an existing plan. Phase 1-2 are complete. Should I continue with Phase 3?"

---

## Example 4: Learning in Action

**Session 5 brain file (after 5 sessions):**

```markdown
# Smart Donkey Brain
> Updated: 2026-03-06 | Sessions: 5

## User Preferences
- Prefers Chinese for docs and commit messages
- Always run turbo build after changes (9/9 expected)
- Likes concise progress updates, not verbose explanations

## Codebase Patterns
- Monorepo: pnpm workspaces + turborepo
- Types go in src/types/, barrel exported via index.ts
- Tests: Vitest, co-located in __tests__/ dirs
- DB: Prisma + SQLite, BigInt for timestamps

## What Works Well
- Read MovieFlow source first, then adapt to Donkey types
- Parallel file creation (Write tool) for independent files
- Build verification after each logical phase

## Mistakes to Avoid
- Don't use require() in ESM context — use static imports
- Prisma Int overflows with epoch ms — use BigInt
- Don't run prisma generate in build script (DLL lock conflict)
- Express 5 needs explicit RouterType annotation for pnpm

## Architecture Notes
- Kernel -> Subsystem dependency, never reverse
- Subsystems communicate via Artifact + EventBus only
- All file I/O through ArtifactStore abstraction

## Debugging Playbook
- TS2742: pnpm hoisting issue -> add explicit type annotation
- EPERM on .dll: another process using Prisma -> kill or separate
- turbo cache stale: delete .turbo/ or use --force
```
