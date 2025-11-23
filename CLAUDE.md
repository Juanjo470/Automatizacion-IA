# CLAUDE.md - AI Assistant Guide

This file provides context and guidelines for AI assistants working with this repository.

## Project Overview

**Repository**: Automatizacion-IA (AI Automation)
**Owner**: Juanjo470
**Purpose**: AI-powered automation project

This repository is in the initial development phase and is being set up for AI automation workflows.

## Repository Structure

```
Automatizacion-IA/
├── CLAUDE.md          # AI assistant guidelines (this file)
└── (project files to be added)
```

> **Note**: This is a new repository. Structure will be updated as the project develops.

## Development Guidelines

### Git Workflow

1. **Branch Naming**:
   - Feature branches: `feature/<description>`
   - Bug fixes: `fix/<description>`
   - Claude Code sessions: `claude/<session-id>`

2. **Commit Messages**:
   - Use clear, descriptive commit messages
   - Start with a verb (Add, Update, Fix, Remove, Refactor)
   - Keep first line under 72 characters
   - Example: `Add initial project structure and configuration`

3. **Pull Requests**:
   - Provide clear description of changes
   - Reference related issues when applicable

### Code Standards

- Write clean, readable, and maintainable code
- Include appropriate comments for complex logic
- Follow language-specific conventions (to be defined as project evolves)
- Prioritize security best practices

### File Organization

- Keep related files grouped in logical directories
- Use clear, descriptive file names
- Maintain separation of concerns

## For AI Assistants

### When Working on This Repository

1. **Before Making Changes**:
   - Read existing files to understand context
   - Check for existing patterns and conventions
   - Review recent commits for project direction

2. **When Writing Code**:
   - Follow established patterns in the codebase
   - Keep changes focused and minimal
   - Avoid over-engineering solutions
   - Test changes when testing infrastructure exists

3. **Documentation**:
   - Update this file when adding significant new features or patterns
   - Keep README.md current with setup instructions
   - Document complex logic inline

4. **Security**:
   - Never commit secrets, API keys, or credentials
   - Use environment variables for sensitive configuration
   - Follow OWASP security guidelines

### Common Tasks

| Task | Approach |
|------|----------|
| Add new feature | Create focused implementation, follow existing patterns |
| Fix bug | Identify root cause, minimal fix, add test if possible |
| Refactor | Small incremental changes, preserve behavior |
| Documentation | Clear, concise, keep updated |

## Quick Reference

### Useful Commands

```bash
# Git basics
git status                  # Check current state
git add .                   # Stage all changes
git commit -m "message"     # Commit changes
git push -u origin <branch> # Push to remote

# Future commands (to be added as project develops)
# npm install / pip install / etc.
# npm test / pytest / etc.
# npm run build / etc.
```

## Project Status

- [x] Repository initialized
- [x] CLAUDE.md created
- [ ] Project structure defined
- [ ] Core functionality implemented
- [ ] Documentation completed
- [ ] Testing infrastructure set up

---

*Last updated: 2025-11-23*
*This file should be updated as the project evolves.*
