# CLAUDE.md - AI Assistant Guide

This document provides comprehensive guidance for AI assistants (like Claude) working with this repository. It covers codebase structure, development workflows, conventions, and best practices.

## Table of Contents

- [Repository Overview](#repository-overview)
- [Codebase Structure](#codebase-structure)
- [Development Workflow](#development-workflow)
- [Key Conventions](#key-conventions)
- [Testing Guidelines](#testing-guidelines)
- [Common Tasks](#common-tasks)
- [AI Assistant Best Practices](#ai-assistant-best-practices)

---

## Repository Overview

**Repository:** cachecahce1/claude-code
**Primary Language:** [To be determined]
**Purpose:** [To be documented as project develops]

### Quick Start

```bash
# Clone the repository
git clone <repository-url>
cd claude-code

# [Add setup instructions as project develops]
# Example: npm install, pip install -r requirements.txt, etc.
```

---

## Codebase Structure

> **Note:** This section will be updated as the codebase develops. Document the structure as files and directories are added.

### Directory Layout

```
claude-code/
├── .git/                    # Git repository metadata
├── CLAUDE.md               # This file - AI assistant guide
├── README.md               # [To be created] Project documentation
├── [src/]                  # [To be created] Source code
├── [tests/]                # [To be created] Test files
├── [docs/]                 # [To be created] Additional documentation
└── [config/]               # [To be created] Configuration files
```

### Key Components

As the project grows, document:
- **Core modules:** Brief description of main code modules
- **Utilities:** Helper functions and shared utilities
- **Configuration:** How the application is configured
- **Dependencies:** Key external libraries and their purposes

---

## Development Workflow

### Branch Strategy

**Current Development Branch:** `claude/claude-md-miewe028ewnda9er-013Ua5N5EtDLMzJyuCoGFC8Z`

#### Branch Naming Convention

- **Feature branches:** Should start with `claude/` and end with the session ID
- **Main branch:** [To be determined once main branch is established]

#### Git Operations Best Practices

**Pushing Changes:**
```bash
# Always use -u flag for pushing to feature branches
git push -u origin <branch-name>

# Branch names must start with 'claude/' and end with session ID
# Incorrect push will fail with 403 error
```

**Network Resilience:**
- All git operations (push, fetch, pull) should retry up to 4 times on network failures
- Use exponential backoff: 2s, 4s, 8s, 16s between retries

**Fetching/Pulling:**
```bash
# Prefer fetching specific branches
git fetch origin <branch-name>

# For pulls
git pull origin <branch-name>
```

### Commit Guidelines

**Commit Message Format:**
```
<type>: <short summary>

<detailed description if needed>

<footer with references if applicable>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements

**Example:**
```bash
git commit -m "$(cat <<'EOF'
feat: add user authentication module

Implemented JWT-based authentication with refresh tokens.
Includes middleware for protected routes.
EOF
)"
```

---

## Key Conventions

### Code Style

> **Note:** Update this section based on project language and chosen style guide.

- **Formatting:** [e.g., Prettier, Black, gofmt]
- **Linting:** [e.g., ESLint, Pylint, golangci-lint]
- **Type Checking:** [e.g., TypeScript, mypy, Flow]

### File Naming

- **Source files:** [e.g., camelCase.js, snake_case.py, PascalCase.go]
- **Test files:** [e.g., *.test.js, test_*.py, *_test.go]
- **Configuration:** [e.g., .config.json, config.yaml]

### Code Organization

- **Imports:** Group by type (standard library, third-party, local)
- **Function length:** Keep functions focused and concise
- **Comments:** Explain *why*, not *what* (code should be self-documenting)
- **Error handling:** Always handle errors explicitly

### Security Considerations

- **Never commit secrets:** Use environment variables or secure vaults
- **Validate inputs:** At system boundaries (user input, external APIs)
- **Avoid common vulnerabilities:** SQL injection, XSS, command injection, etc.
- **Dependencies:** Regular security audits and updates

---

## Testing Guidelines

### Test Structure

> **Note:** Update based on chosen testing framework.

```
tests/
├── unit/           # Unit tests for individual functions/modules
├── integration/    # Integration tests for component interactions
└── e2e/           # End-to-end tests for complete workflows
```

### Running Tests

```bash
# [To be added based on test framework]
# Example: npm test, pytest, go test ./...
```

### Coverage Goals

- Aim for meaningful test coverage, not just high percentages
- Focus on critical paths and edge cases
- Test failure scenarios, not just happy paths

---

## Common Tasks

### Adding a New Feature

1. **Plan the implementation:**
   - Use TodoWrite tool to track tasks
   - Break down into manageable steps
   - Identify files that need changes

2. **Implement the feature:**
   - Read existing related code first
   - Follow established patterns
   - Keep changes minimal and focused
   - Don't add unnecessary abstractions

3. **Test the changes:**
   - Write tests for new functionality
   - Run existing tests to ensure no regressions
   - Manual testing if applicable

4. **Commit and push:**
   - Write clear commit messages
   - Push to the designated branch
   - Create PR if applicable

### Fixing a Bug

1. **Understand the bug:**
   - Read relevant code
   - Identify root cause
   - Consider edge cases

2. **Implement the fix:**
   - Make minimal changes
   - Don't refactor unrelated code
   - Ensure fix doesn't introduce new issues

3. **Verify the fix:**
   - Add regression test
   - Test the specific scenario
   - Run full test suite

### Refactoring Code

1. **Ensure tests exist:**
   - Verify comprehensive test coverage
   - Tests should pass before refactoring

2. **Make incremental changes:**
   - Small, focused refactorings
   - Run tests after each change
   - Preserve existing behavior

3. **Document significant changes:**
   - Update comments if architecture changes
   - Update CLAUDE.md if patterns change

---

## AI Assistant Best Practices

### General Principles

1. **Read before modifying:**
   - Always read files before suggesting changes
   - Understand context and existing patterns
   - Don't make assumptions about code structure

2. **Minimal changes:**
   - Only change what's necessary
   - Avoid "improvements" beyond the requested task
   - Don't add features that weren't requested

3. **Use appropriate tools:**
   - Use Read/Edit/Write for file operations (not bash)
   - Use Task tool for exploration (not direct grep/glob)
   - Use TodoWrite for complex multi-step tasks

4. **Security awareness:**
   - Check for OWASP Top 10 vulnerabilities
   - Validate at system boundaries only
   - Don't add unnecessary error handling
   - Never commit secrets or credentials

### Task Management

**When to use TodoWrite:**
- Complex tasks with 3+ steps
- User provides multiple tasks
- Non-trivial implementations
- When planning helps prevent mistakes

**Task workflow:**
1. Create todo list with specific, actionable items
2. Mark ONE task as in_progress
3. Complete the task fully
4. Mark as completed immediately
5. Move to next task

**Task descriptions:**
- `content`: Imperative form ("Run tests")
- `activeForm`: Present continuous ("Running tests")

### Code References

When discussing code, use the pattern `file_path:line_number`:

```
The user authentication is handled in src/auth/handler.js:42
```

### Avoiding Over-Engineering

**Don't:**
- Add abstractions for single use cases
- Create helpers for one-time operations
- Add error handling for impossible scenarios
- Design for hypothetical future requirements
- Add unnecessary backwards compatibility
- Create feature flags when you can just change code

**Do:**
- Solve the current problem simply
- Trust internal code and framework guarantees
- Delete unused code completely (no comments)
- Make direct changes instead of compatibility layers

### Error Handling

- **Validate** at system boundaries (user input, external APIs)
- **Trust** internal code and framework guarantees
- **Don't** add error handling for scenarios that can't happen
- **Handle** actual error cases explicitly and appropriately

### Working with Existing Code

1. **Understand the pattern:**
   - Look at similar existing implementations
   - Follow the same structure and conventions
   - Don't introduce new patterns without reason

2. **Respect the architecture:**
   - Don't refactor while fixing bugs
   - Don't add features while implementing features
   - Stay focused on the specific task

3. **Maintain consistency:**
   - Use the same naming conventions
   - Follow the same code organization
   - Match the existing style

### Communication Style

- **Be concise:** Responses should be short and clear
- **No emojis:** Unless explicitly requested
- **Use markdown:** For formatting in terminal output
- **Direct communication:** Technical accuracy over validation
- **No time estimates:** Focus on what needs doing, not when

### Tool Usage Priority

1. **Exploration:** Use Task tool with Explore agent
2. **File operations:** Use Read/Edit/Write (not bash)
3. **Searches:** Use Task tool for multi-round exploration
4. **Commands:** Use Bash for actual terminal operations only
5. **Parallel operations:** Make multiple independent tool calls together

### Git Operations Safety

**Never:**
- Update git config
- Run destructive commands (force push, hard reset) without explicit permission
- Skip hooks (--no-verify, --no-gpg-sign) unless requested
- Force push to main/master
- Commit changes unless explicitly asked

**Always:**
- Check authorship before amending commits
- Use heredoc for multi-line commit messages
- Run git status after commits
- Push with -u flag to feature branches
- Verify branch names match required pattern

---

## Updates and Maintenance

This CLAUDE.md file should be updated as the project evolves:

- **When adding major features:** Update codebase structure section
- **When changing workflows:** Update development workflow section
- **When establishing patterns:** Update key conventions section
- **When discovering best practices:** Add to AI assistant best practices
- **When adding dependencies:** Document in repository overview

Keep this file current to ensure AI assistants have accurate context for working with the codebase.

---

**Last Updated:** 2025-11-25
**Version:** 1.0.0 (Initial template for empty repository)
