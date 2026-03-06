# Contributing to Smart Donkey

Thank you for your interest in contributing to Smart Donkey!

## How to Contribute

### Reporting Issues

- Use GitHub Issues to report bugs or suggest features
- Include your Claude Code version and OS
- For bugs, describe: what you did, what you expected, what happened

### Pull Requests

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/my-feature`
3. Make your changes
4. Test the skill by installing it locally:
   ```bash
   # Copy to your Claude Code skills directory
   cp -r . ~/.claude/skills/smart-donkey
   # Test with: /smart-donkey, /smart-donkey-status, /smart-donkey-learn
   ```
5. Submit a pull request

### Skill Development Guidelines

- Keep `SKILL.md` files under 500 lines
- Move detailed reference material to `references/` directory
- Templates go in `templates/` directory
- Test with both English and Chinese prompts
- Ensure the skill works on Windows, macOS, and Linux

### Commit Messages

Format: `type: description`

Types: `feat`, `fix`, `docs`, `refactor`, `test`

Examples:
- `feat: add project-type-aware planning templates`
- `fix: brain file not loading on Windows paths`
- `docs: add example for monorepo workflows`

## Code of Conduct

Be kind, be constructive, be helpful.
