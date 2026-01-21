# Changelog

All notable changes to Ralph for Claude Code CLI will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.2.0] - 2026-01-21

### Added
- **Architecture-Driven Edge Case Testing**: Ralph now automatically detects architectural patterns in project documentation (CLAUDE.md/README) and adds corresponding edge-case tests
  - Detects "offline sync"/"batch upload" → Adds out-of-order event tests
  - Detects "idempotency"/"concurrent" → Adds race condition tests
  - Detects "event-sourced"/"event handler" → Adds missing dependency tests
  - Detects "retry"/"distributed" → Adds partial failure tests
  - Zero overhead for simple projects without these patterns
  - Catches real-world bugs before they reach code review

### Why This Matters
Projects with complex architectures (event-sourcing, offline sync, distributed systems) require testing edge cases that happy-path tests miss. This feature ensures Ralph tests what matters based on your architecture, without adding complexity to simple CRUD apps.

## [2.1.0] - 2026-01-16

### Added
- Initial fork from Ralph adapted for Claude Code CLI
- Support for Feature and Backlog modes
- 12 built-in skills for PRD generation, testing, and maintenance
- Automatic PR creation with GitHub CLI integration
- Progress tracking and pattern learning
- CLAUDE.md/AGENTS.md auto-updating
- Browser testing support (best effort)

[2.2.0]: https://github.com/peakyragnar/ralph-cc-loop/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/peakyragnar/ralph-cc-loop/releases/tag/v2.1.0
