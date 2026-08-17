# Bilawal Ali Dev Workflows — Claude Code Plugin Marketplace

Two Claude Code skills that turn Claude into a disciplined senior developer / architect:

- **existing-project-dev** — for working on existing/production codebases: understand before changing, minimal safe changes, docs stay in sync.
- **new-project-architect** — for brand-new projects: requirements → business logic → architecture → data model → API → implementation → tests → docs.

These are **instruction-only skills** (plain Markdown with YAML frontmatter). They do not run any scripts, hooks, or external code, and do not access the network.

## Install

```
/plugin marketplace add mba8487143/dev-workflows
/plugin install existing-project-dev
/plugin install new-project-architect
```

## Usage

Claude Code automatically triggers the right skill based on context (e.g. "fix a bug in this existing repo" vs "start a new project from scratch"). You can also reference them explicitly in your prompt.

## License

MIT — free to use, modify, and redistribute.
