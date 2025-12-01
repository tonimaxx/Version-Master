# Git, Monorepos & Changelog Management

## Overview

Version control and versioning are deeply intertwined. Git tags, branching strategies, monorepo tooling, and changelog management all play crucial roles in software versioning.

---

## Git Tags for Versioning

### Tag Format Conventions

```
With 'v' prefix (most common):
v1.0.0
v2.3.1-beta.1
v1.0.0-rc.1

Without prefix (also common):
1.0.0
2.3.1-beta.1

Package-scoped (monorepos):
@myorg/package-a@1.0.0
package-a-v1.0.0
package-a/v1.0.0
```

### Annotated vs Lightweight Tags

```bash
# Annotated tag (recommended for releases)
git tag -a v1.0.0 -m "Release version 1.0.0"

# Lightweight tag (just a pointer)
git tag v1.0.0

# Signed tag (with GPG)
git tag -s v1.0.0 -m "Signed release 1.0.0"
```

**When to use which:**
- **Annotated:** Releases, important milestones (has author, date, message)
- **Lightweight:** Temporary markers, internal use
- **Signed:** High-security releases, compliance requirements

### Creating Release Tags

```bash
# Tag current commit
git tag -a v1.0.0 -m "Release 1.0.0"

# Tag specific commit
git tag -a v1.0.0 abc123f -m "Release 1.0.0"

# Push single tag
git push origin v1.0.0

# Push all tags
git push origin --tags

# Delete tag locally
git tag -d v1.0.0

# Delete tag remotely
git push origin --delete v1.0.0
```

### Viewing Tags

```bash
# List all tags
git tag

# List tags matching pattern
git tag -l "v1.*"

# Show tag details
git show v1.0.0

# List tags with dates
git tag -l --format='%(refname:short) %(creatordate:short)'
```

---

## git describe

`git describe` generates human-readable version strings from tags.

### Basic Usage

```bash
# On a tagged commit
$ git describe
v1.0.0

# 5 commits after tag
$ git describe
v1.0.0-5-gabc123f
│       │  │
│       │  └── Commit SHA prefix
│       └── Number of commits since tag
└── Most recent tag
```

### Options

```bash
# Always include commit info (even on tagged commit)
git describe --long
# v1.0.0-0-gabc123f

# Use all tags (not just annotated)
git describe --tags

# Match specific pattern
git describe --match "v[0-9]*"

# Include dirty state
git describe --dirty
# v1.0.0-5-gabc123f-dirty
```

### Using in Build Systems

```bash
# Package.json version
VERSION=$(git describe --tags --always)

# Docker tag
docker build -t myapp:$(git describe --tags --always) .

# CMake
execute_process(
  COMMAND git describe --tags --always
  OUTPUT_VARIABLE GIT_VERSION
)
```

---

## Branch Strategies and Versioning

### GitFlow

```
main (production releases)
├── v1.0.0  ←─────────────────────────────┐
├── v1.1.0  ←─────────────────┐           │
│                              │           │
develop (integration)          │           │
├───────────────────────────────┴───────────┴───► continuous
│
├── feature/user-auth ────────► merged to develop
├── feature/new-api ──────────► merged to develop
│
├── release/1.1.0 ────────────► tag v1.1.0, merge to main & develop
│
└── hotfix/1.0.1 ─────────────► tag v1.0.1, merge to main & develop
```

**Version tags:** Created on `main` after release branch merge

### Trunk-Based Development

```
main (trunk)
├── v1.0.0 (tag)
├── commit
├── commit
├── commit
├── v1.1.0 (tag)
├── commit
└── ...

Feature branches (short-lived):
├── feature/quick-fix ──► merged to main within hours/days
```

**Version tags:** Created directly on `main` for releases

### Release Branches

```
main
├── release/1.0 ────► v1.0.0, v1.0.1, v1.0.2 (patches)
├── release/1.1 ────► v1.1.0, v1.1.1 (patches)
├── release/2.0 ────► v2.0.0, v2.0.1 (patches)
```

**Version tags:** Created on respective release branches

---

## Monorepo Versioning

### Versioning Strategies

**Fixed/Locked (all packages same version):**
```
packages/
├── core/package.json      # version: "1.0.0"
├── cli/package.json       # version: "1.0.0"
└── utils/package.json     # version: "1.0.0"

All bump together to "1.0.1" on any change.
```

**Independent (per-package versioning):**
```
packages/
├── core/package.json      # version: "2.3.0"
├── cli/package.json       # version: "1.5.2"
└── utils/package.json     # version: "3.0.1"

Each package versions independently.
```

### Lerna

```json
// lerna.json (fixed mode)
{
  "version": "1.0.0",
  "packages": ["packages/*"]
}

// lerna.json (independent mode)
{
  "version": "independent",
  "packages": ["packages/*"]
}
```

```bash
# Bump versions
lerna version

# Bump to specific version
lerna version 1.0.1

# Publish to npm
lerna publish
```

### Changesets

```bash
# Add a changeset (describes the change)
npx changeset

# Generates file like .changeset/brave-tiger-laugh.md
---
"@myorg/core": minor
"@myorg/cli": patch
---

Added new feature to core and fixed bug in cli.
```

```bash
# Apply changesets and bump versions
npx changeset version

# Publish packages
npx changeset publish
```

### Nx

```bash
# Version with Nx
nx release version

# Changelog generation
nx release changelog

# Full release
nx release
```

### Turborepo

```json
// turbo.json
{
  "pipeline": {
    "build": {
      "outputs": ["dist/**"]
    }
  }
}
```

Turborepo focuses on build orchestration; versioning typically uses Changesets.

---

## Conventional Commits

A specification for structured commit messages that enable automated versioning.

### Format

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Types

```
feat:     New feature                    → MINOR bump
fix:      Bug fix                        → PATCH bump
docs:     Documentation only             → No release
style:    Formatting, semicolons         → No release
refactor: Code change, no feature/fix    → No release
perf:     Performance improvement        → PATCH bump
test:     Adding tests                   → No release
chore:    Maintenance                    → No release
ci:       CI configuration               → No release
build:    Build system changes           → No release
```

### Breaking Changes

```
feat!: remove deprecated API

BREAKING CHANGE: The old API has been removed.
Migrate to the new API before upgrading.

# Or in footer
feat: new authentication system

BREAKING CHANGE: Authentication flow changed completely.
```

Breaking changes trigger MAJOR version bump.

### Examples

```bash
# Simple feature
git commit -m "feat: add user profile page"

# Bug fix with scope
git commit -m "fix(auth): correct token expiration check"

# Breaking change
git commit -m "feat!: redesign API response format"

# Multi-line with body
git commit -m "feat(api): add pagination support

Implemented cursor-based pagination for all list endpoints.
Default page size is 20 items.

Closes #123"
```

---

## Changelog Management

### Keep a Changelog Format

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- New feature X

### Changed
- Updated dependency Y

## [1.1.0] - 2024-01-15

### Added
- User profile page (#123)
- API pagination support (#125)

### Fixed
- Authentication token expiration (#124)

### Deprecated
- Old authentication endpoint (use /v2/auth)

## [1.0.0] - 2024-01-01

### Added
- Initial release

[Unreleased]: https://github.com/user/repo/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/user/repo/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/user/repo/releases/tag/v1.0.0
```

### Changelog Sections

```
Added       → New features
Changed     → Changes in existing functionality
Deprecated  → Soon-to-be removed features
Removed     → Removed features
Fixed       → Bug fixes
Security    → Security vulnerability fixes
```

### Auto-Generating Changelogs

**conventional-changelog:**
```bash
npx conventional-changelog -p angular -i CHANGELOG.md -s
```

**standard-version:**
```bash
npx standard-version
# Bumps version, updates CHANGELOG.md, creates tag
```

**semantic-release:**
```yaml
# .releaserc
{
  "plugins": [
    "@semantic-release/commit-analyzer",
    "@semantic-release/release-notes-generator",
    "@semantic-release/changelog",
    "@semantic-release/npm",
    "@semantic-release/git",
    "@semantic-release/github"
  ]
}
```

**release-please (Google):**
```yaml
# .github/workflows/release-please.yml
name: Release Please
on:
  push:
    branches: [main]
jobs:
  release-please:
    runs-on: ubuntu-latest
    steps:
      - uses: google-github-actions/release-please-action@v4
        with:
          release-type: node
```

---

## Release Automation

### GitHub Releases

```bash
# Create release from tag
gh release create v1.0.0 --title "Version 1.0.0" --notes "Release notes..."

# Create release with auto-generated notes
gh release create v1.0.0 --generate-notes

# Upload assets
gh release upload v1.0.0 dist/*.tar.gz
```

### GitHub Actions Release Workflow

```yaml
name: Release

on:
  push:
    tags:
      - 'v*'

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build
        run: npm run build

      - name: Create Release
        uses: softprops/action-gh-release@v1
        with:
          files: dist/*
          generate_release_notes: true
```

### GitLab Releases

```yaml
release:
  stage: release
  only:
    - tags
  script:
    - echo "Creating release for $CI_COMMIT_TAG"
  release:
    tag_name: $CI_COMMIT_TAG
    description: 'Release $CI_COMMIT_TAG'
```

---

## Version Automation Tools

### semantic-release

Fully automated version management:

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    branches: [main]
jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npx semantic-release
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

**What it does:**
1. Analyzes commits since last release
2. Determines version bump (major/minor/patch)
3. Generates changelog
4. Creates git tag
5. Publishes to npm (if configured)
6. Creates GitHub release

### standard-version

Local version management:

```bash
# First release
npx standard-version --first-release

# Normal release (auto-detect bump)
npx standard-version

# Specific bump
npx standard-version --release-as minor
npx standard-version --release-as 1.2.0

# Pre-release
npx standard-version --prerelease alpha
# 1.0.0 → 1.0.1-alpha.0
```

### release-it

Configurable release tool:

```json
// .release-it.json
{
  "git": {
    "commitMessage": "chore: release v${version}"
  },
  "github": {
    "release": true
  },
  "npm": {
    "publish": true
  }
}
```

```bash
npx release-it
npx release-it minor
npx release-it --ci
```

---

## Pre-commit Hooks for Versioning

### commitlint

Enforce conventional commits:

```bash
npm install --save-dev @commitlint/cli @commitlint/config-conventional
```

```javascript
// commitlint.config.js
module.exports = {
  extends: ['@commitlint/config-conventional']
};
```

```yaml
# .husky/commit-msg
npx --no -- commitlint --edit "$1"
```

### commitizen

Interactive commit message helper:

```bash
npm install --save-dev commitizen cz-conventional-changelog
```

```json
// package.json
{
  "config": {
    "commitizen": {
      "path": "cz-conventional-changelog"
    }
  }
}
```

```bash
# Instead of git commit
npx cz
# Interactive prompts for type, scope, description, etc.
```

---

## Monorepo Tag Conventions

### Scoped Tags

```
# Package-specific tags
@myorg/core@1.0.0
@myorg/cli@2.3.0
@myorg/utils@1.5.0

# Or without scope
core-v1.0.0
cli-v2.3.0
utils-v1.5.0
```

### Finding Package Versions

```bash
# Tags for specific package
git tag -l "@myorg/core@*"

# Latest tag for package
git describe --tags --match "@myorg/core@*" --abbrev=0
```

---

## Migration Between Version Schemes

### Adding Git Tags to Existing Project

```bash
# Tag historical releases based on changelog/history
git tag -a v1.0.0 abc1234 -m "Release 1.0.0 (historical)"
git tag -a v1.1.0 def5678 -m "Release 1.1.0 (historical)"

# Push all tags
git push origin --tags
```

### Moving from Manual to Automated Versioning

1. Ensure current version is tagged
2. Configure conventional commits
3. Set up commitlint
4. Configure semantic-release or alternative
5. Document the new process

---

## Best Practices

### Git Tags

```
✓ Use annotated tags for releases
✓ Include version in tag message
✓ Sign tags for high-security projects
✓ Use consistent prefix (v1.0.0 or 1.0.0)
✗ Don't delete published tags
✗ Don't move tags to different commits
```

### Changelogs

```
✓ Maintain CHANGELOG.md in repository
✓ Follow Keep a Changelog format
✓ Link to issues/PRs
✓ Include migration guides for breaking changes
✗ Don't auto-generate without review
✗ Don't let changelog become stale
```

### Monorepos

```
✓ Choose fixed or independent versioning early
✓ Use changesets or similar for tracking
✓ Document version relationships
✓ Automate release process
✗ Don't mix versioning strategies
✗ Don't forget to version internal dependencies
```

---

## GPT Guidance

When users ask about Git/monorepo versioning:

1. **Clarify the setup**: Single repo vs monorepo
2. **Identify the goal**: Manual vs automated releases
3. **Recommend appropriate tools**: Lerna, changesets, semantic-release
4. **Explain conventions**: Conventional commits, changelog format
5. **Provide examples**: Git commands, configuration snippets

### Common Questions

**Q: "How do I create a release tag?"**
A: Use `git tag -a v1.0.0 -m "Release 1.0.0"` for an annotated tag, then `git push origin v1.0.0` to push it. Annotated tags are recommended for releases as they include author and date.

**Q: "What's the difference between Lerna fixed and independent versioning?"**
A: Fixed mode gives all packages the same version number (simpler, shows they're a cohesive unit). Independent mode allows each package to version separately (more flexible, better for loosely coupled packages).

**Q: "Should I use conventional commits?"**
A: Yes, if you want automated version bumping and changelog generation. The structured format (`feat:`, `fix:`, etc.) allows tools like semantic-release to automatically determine version bumps.

**Q: "How do I generate a changelog automatically?"**
A: Use conventional commits for your commit messages, then tools like semantic-release, standard-version, or conventional-changelog can auto-generate CHANGELOG.md from your commit history.

**Q: "What does `git describe` output mean?"**
A: Output like `v1.0.0-5-gabc123f` means: most recent tag is `v1.0.0`, current commit is 5 commits after that tag, and the commit SHA starts with `abc123f`. It's useful for identifying exactly where you are relative to releases.
