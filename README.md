# Claude GitHub Actions

This repository demonstrates how to integrate Claude AI code review and security review into your CI/CD pipeline using GitHub Actions.

## Overview

This project provides three GitHub Actions workflows that leverage Claude AI to enhance your development workflow:

1. **Automated Code Review** - Comprehensive code quality reviews on every pull request
2. **Security Review** - Automated security vulnerability scanning on pull requests
3. **Interactive Claude Assistant** - On-demand Claude assistance via @mentions

## Workflows

### 1. Automated Code Review (`.github/workflows/claude-code-review.yml`)

Automatically reviews pull requests using Claude with a pragmatic quality framework.

**Triggers:**
- Pull request opened
- New commits pushed to PR
- PR marked ready for review
- PR reopened

**Features:**
- Structured review using FECE framework (Fact, Empathy, Context, Effect)
- MoSCoW prioritization (Must Have, Should Have, Could Have)
- Focuses on architecture, design, quality, testing, and performance
- Progress tracking and metrics collection
- Inline code comments on specific lines

**Required Permissions:**
```yaml
permissions:
  contents: read
  pull-requests: write
  issues: read
  id-token: write
```

### 2. Security Review (`.github/workflows/security.yml`)

Performs security-focused analysis on pull requests to identify vulnerabilities.

**Triggers:**
- Pull request opened
- New commits pushed to PR
- PR reopened

**Features:**
- Security vulnerability detection
- Automatic PR comments with findings
- Uses Claude Sonnet 4.5 for deep analysis

**Required Permissions:**
```yaml
permissions:
  pull-requests: write
  contents: read
```

### 3. Interactive Claude Assistant (`.github/workflows/claude.yml`)

Provides on-demand Claude assistance by mentioning @claude in issues or pull requests.

**Triggers:**
- Issue comments containing "@claude"
- PR review comments containing "@claude"
- PR reviews containing "@claude"
- New issues with "@claude" in title or body

**Features:**
- Responds to natural language requests
- Can read CI results on PRs
- Configurable with custom prompts
- Supports custom Claude arguments for model selection and tool permissions

**Required Permissions:**
```yaml
permissions:
  contents: read
  pull-requests: read
  issues: read
  id-token: write
  actions: read  # For reading CI results
```

## Setup

### 1. Required Secrets

Add the following secrets to your repository (Settings > Secrets and variables > Actions):

- `CLAUDE_CODE_OAUTH_TOKEN` - OAuth token for Claude Code action (required for workflows 1 & 3)
- `ANTHROPIC_API_KEY` - API key for Claude security review (required for workflow 2)

### 2. Copy Workflows

Copy the `.github/workflows/` directory to your repository:

```bash
cp -r .github/workflows/ /path/to/your/repo/.github/
```

### 3. Customize (Optional)

Edit the workflow files to customize:
- Claude model (`--model claude-sonnet-4-5`)
- Allowed tools (`--allowedTools`)
- Review prompts and criteria
- Trigger conditions

## Usage

### Automated Reviews

Simply create or update a pull request. Claude will automatically:
1. Review code quality and architecture
2. Scan for security vulnerabilities
3. Post findings as PR comments

### Interactive Assistance

Mention @claude in any issue or PR comment with your request:

```
@claude Can you analyze the performance implications of this change?
```

```
@claude Please update the PR description with a summary of changes
```

## Model Configuration

All workflows use Claude Sonnet 4.5 by default. To change the model, update the `claude_args` or `claude-model` parameters:

```yaml
claude_args: '--model claude-sonnet-4-5'
# or
claude-model: claude-sonnet-4-5
```

See [Claude Models Documentation](https://docs.claude.com/en/docs/about-claude/models) for available models.

## Review Philosophy

The code review workflow follows these principles:

- **Net Positive > Perfection** - Approve if PR improves codebase health
- **Block Only Critical** - Must Have items represent production risk or significant future rework
- **Empathetic** - Acknowledge effort, provide clear fixes
- **Pragmatic** - Minimize future maintenance cost

## Resources

- [Claude Code Action Documentation](https://github.com/anthropics/claude-code-action)
- [Claude Security Review Action](https://github.com/anthropics/claude-code-security-review)
- [Claude Models](https://docs.claude.com/en/docs/about-claude/models)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)

## License

MIT