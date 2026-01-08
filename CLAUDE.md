# CLAUDE.md - AI Assistant Guide

This document provides essential context for AI assistants (like Claude) working with this repository. It outlines the codebase structure, development workflows, and key conventions to follow.

## Table of Contents

- [Repository Overview](#repository-overview)
- [Codebase Structure](#codebase-structure)
- [Development Workflow](#development-workflow)
- [Key Conventions](#key-conventions)
- [Testing Guidelines](#testing-guidelines)
- [Deployment Process](#deployment-process)
- [Common Tasks](#common-tasks)
- [Troubleshooting](#troubleshooting)

---

## Repository Overview

**Repository:** rohmannjoshua-collab/Test
**Status:** New repository (no initial commits yet)

### Purpose

[To be filled: Describe the main purpose and goals of this project]

### Tech Stack

[To be filled: List the primary technologies, frameworks, and languages used]

Example:
- **Language:** [JavaScript/TypeScript/Python/Go/etc.]
- **Framework:** [React/Django/Express/etc.]
- **Database:** [PostgreSQL/MongoDB/etc.]
- **Build Tools:** [Webpack/Vite/etc.]
- **Testing:** [Jest/Pytest/etc.]

---

## Codebase Structure

### Directory Layout

```
/
├── src/              [Main source code]
├── tests/            [Test files]
├── docs/             [Documentation]
├── scripts/          [Build and utility scripts]
├── config/           [Configuration files]
└── .github/          [GitHub workflows and templates]
```

[To be updated: Provide actual directory structure as project develops]

### Key Files

- **package.json / requirements.txt / go.mod**: Dependency management
- **.gitignore**: Specifies intentionally untracked files
- **README.md**: User-facing documentation
- **CLAUDE.md**: This file - AI assistant guide

### Module Organization

[To be filled: Explain how code is organized into modules/packages]

---

## Development Workflow

### Branch Strategy

- **Main Branch:** `main` (or specify if different)
- **Feature Branches:** `claude/claude-md-mk4powexxvcarxwt-rSIRq` format
  - Pattern: `claude/<descriptive-name>-<session-id>`
  - IMPORTANT: Always push to branches starting with `claude/` and ending with session ID

### Git Practices

#### Making Commits

1. **Stage changes thoughtfully**
   ```bash
   git add <relevant-files>
   ```

2. **Write descriptive commit messages**
   ```bash
   git commit -m "Add feature: brief description

   Detailed explanation of what changed and why."
   ```

3. **Push to feature branch**
   ```bash
   git push -u origin <branch-name>
   ```
   - CRITICAL: Branch must start with `claude/` and end with session ID
   - Retry with exponential backoff (2s, 4s, 8s, 16s) on network errors
   - If push fails with 403: verify branch name format

#### Creating Pull Requests

1. Ensure all changes are committed and pushed
2. Use `gh pr create` with descriptive title and body
3. Include:
   - Summary of changes (1-3 bullet points)
   - Test plan (checklist of verification steps)

Example:
```bash
gh pr create --title "Add feature X" --body "$(cat <<'EOF'
## Summary
- Implemented feature X
- Updated documentation
- Added tests

## Test plan
- [ ] Run test suite
- [ ] Manual verification of feature X
- [ ] Check documentation renders correctly
EOF
)"
```

### Code Review Expectations

[To be filled: Outline code review process and standards]

---

## Key Conventions

### Code Style

[To be filled: Specify coding standards and style guides]

Examples:
- **Indentation:** Spaces (2/4) or Tabs
- **Naming:** camelCase, snake_case, PascalCase conventions
- **Comments:** When and how to comment code
- **File Naming:** kebab-case, camelCase, etc.

### Commit Message Format

Follow this pattern:
```
<type>: <short description>

<detailed description>

<footer with issue references>
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

### Error Handling

[To be filled: Describe error handling patterns]

### Security Considerations

- Never commit secrets, API keys, or credentials
- Use environment variables for sensitive data
- Review `.gitignore` to exclude sensitive files
- Validate input at system boundaries
- Follow OWASP security best practices

---

## Testing Guidelines

### Running Tests

[To be filled: Commands to run tests]

Example:
```bash
npm test              # Run all tests
npm test -- --watch   # Run tests in watch mode
npm run test:coverage # Run with coverage report
```

### Writing Tests

[To be filled: Testing conventions and patterns]

- Test file naming: `*.test.js` or `*.spec.js`
- Test structure: Arrange-Act-Assert pattern
- Coverage requirements: [specify minimum coverage]

### Test Categories

- **Unit Tests:** Test individual functions/components
- **Integration Tests:** Test component interactions
- **E2E Tests:** Test complete user workflows

---

## Deployment Process

### Environments

[To be filled: Describe deployment environments]

- **Development:** Local development environment
- **Staging:** Pre-production testing
- **Production:** Live environment

### Deployment Steps

[To be filled: Step-by-step deployment process]

---

## Common Tasks

### Adding a New Feature

1. Create feature branch: `claude/<feature-name>-<session-id>`
2. Implement feature following conventions
3. Add tests for new functionality
4. Update documentation
5. Commit and push changes
6. Create pull request

### Fixing a Bug

1. Identify root cause (add tests that reproduce bug)
2. Implement fix
3. Verify tests pass
4. Document fix in commit message
5. Create pull request

### Updating Dependencies

[To be filled: Process for updating dependencies]

### Adding Documentation

- Update relevant `.md` files
- Keep CLAUDE.md in sync with codebase changes
- Include code examples where helpful

---

## Troubleshooting

### Common Issues

[To be filled: Document common problems and solutions]

### Debug Techniques

[To be filled: Recommended debugging approaches]

### Getting Help

- Check existing documentation
- Search issue tracker
- Review recent commits for similar changes

---

## AI Assistant Guidelines

When working as an AI assistant on this repository:

### Before Making Changes

1. **Read before writing:** Always read files before modifying them
2. **Understand context:** Use Grep/Glob to understand related code
3. **Check conventions:** Follow patterns established in the codebase
4. **Plan complex tasks:** Use TodoWrite tool for multi-step tasks

### When Writing Code

1. **Avoid over-engineering:** Make only requested changes
2. **Keep it simple:** Don't add unnecessary abstractions
3. **Security first:** Never introduce vulnerabilities
4. **Test your changes:** Verify code works as expected
5. **Use existing patterns:** Match the style of surrounding code

### When Making Commits

1. **Only commit when requested:** Don't proactively commit
2. **Write clear messages:** Follow commit message conventions
3. **Group related changes:** Logical, atomic commits
4. **Push to correct branch:** Verify branch name format

### When Creating Pull Requests

1. **Analyze all commits:** Review full diff from base branch
2. **Write comprehensive summary:** Explain what and why
3. **Include test plan:** Checklist for verification
4. **Return PR URL:** Let user know where to review

### Communication Style

- Be concise and direct
- Avoid emojis unless requested
- Focus on technical accuracy
- Don't over-validate or praise unnecessarily
- Output text directly, not via bash echo

---

## Maintenance

This document should be updated whenever:
- Project structure changes significantly
- New conventions are established
- Development workflow evolves
- Common patterns emerge
- New tools or frameworks are adopted

**Last Updated:** 2026-01-08
**Updated By:** Claude (Initial creation)

---

## Additional Resources

[To be filled: Links to related documentation, style guides, etc.]

- README.md - User documentation
- CONTRIBUTING.md - Contribution guidelines (if exists)
- API Documentation - [Link]
- Architecture Decision Records - [Link]
