# Contributing to Version Master

Thank you for your interest in contributing to Version Master! This document provides guidelines and instructions for contributing.

## Ways to Contribute

### Reporting Issues

- **Outdated information**: Version timelines, EOL dates, or ecosystem changes
- **Incorrect information**: Technical errors or misleading guidance
- **Missing topics**: Versioning patterns not yet covered
- **Typos and formatting**: Grammar, spelling, or markdown issues

### Submitting Changes

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/add-new-topic`)
3. Make your changes
4. Commit with clear messages (`git commit -m "Add: Ruby versioning patterns"`)
5. Push to your fork (`git push origin feature/add-new-topic`)
6. Open a Pull Request

## Document Structure

Each document follows a consistent structure:

```markdown
# Topic Title

## Overview
Brief introduction to the topic.

## Main Sections
Detailed content with examples.

### Subsections
More specific information.

## GPT Guidance
Instructions for AI assistants using this knowledge.

### Common Questions
Q&A format for typical queries.
```

## Style Guidelines

### Writing Style

- **Be concise**: Get to the point quickly
- **Use examples**: Show, don't just tell
- **Be practical**: Focus on real-world applications
- **Stay neutral**: Present facts, not opinions about tools

### Formatting

- Use code blocks for version strings, commands, and configuration
- Use tables for comparisons and quick references
- Use ASCII diagrams or Mermaid for visualizations
- Include cross-references to related documents

### Code Examples

```markdown
# Good: Specific and practical
`^1.2.3` allows versions `>=1.2.3 <2.0.0`

# Avoid: Vague or abstract
Caret notation is used for version ranges.
```

## Content Guidelines

### Accuracy

- Verify version numbers and dates against official sources
- Link to official documentation when possible
- Note when information may change (e.g., "as of 2024")

### Completeness

- Cover common use cases
- Address edge cases and gotchas
- Include both beginner and advanced content

### Timeliness

- Update EOL dates and support timelines regularly
- Add new ecosystem features as they emerge
- Remove deprecated information

## Review Process

1. All changes are reviewed before merging
2. Reviewers check for accuracy, clarity, and consistency
3. Large changes may require discussion in an issue first
4. Updates to dates/versions may be fast-tracked

## Questions?

Open an issue for any questions about contributing. We're happy to help!

---

Thank you for helping make Version Master better!
