# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a **Claude Code Skills Factory** - a structured workspace for creating, organizing, and managing Claude Code skills using **official Anthropic best practices**.

Skills are model-invoked extensions that Claude autonomously activates based on context (unlike slash commands which are user-invoked).

## Official Skill Creation Process

When the user requests a skill, follow the official 6-step process from Anthropic's skill-creator:

### 1. Understand with Concrete Examples

Ask clarifying questions before creating:
- What functionality should the skill support?
- Can you give examples of how this would be used?
- What would a user say that should trigger this skill?

Don't skip this - understanding concrete usage is critical for effective skills.

### 2. Plan Reusable Resources

Analyze examples to determine needed resources:
- **scripts/**: Is the same code repeatedly rewritten? Deterministic operations needed?
- **references/**: Does Claude need reference docs, schemas, or guides?
- **assets/**: Are there templates or files needed for output?

### 3. Initialize with Official Script

```bash
python scripts/init_skill.py skill-name --path skills/category
```

Categories: `development`, `data-analysis`, `automation`, `documentation`, `testing`, `utilities`

### 4. Edit the Skill

**A. Implement Resources First**
- Add scripts to `scripts/` directory
- Add reference docs to `references/` directory
- Add templates/assets to `assets/` directory
- Delete example files that aren't needed

**B. Update SKILL.md**

**Critical: Use imperative/infinitive form (verb-first), NOT second person**

Good: "To generate API docs, analyze the endpoints and create specs."
Bad: "You should generate API docs by analyzing endpoints."

**Frontmatter structure:**
```yaml
---
name: skill-name  # hyphen-case only
description: Complete explanation with trigger terms. Use third-person. Max 1024 chars.
allowed-tools: Read, Grep, Glob, Bash  # Optional - for readonly skills
---
```

**Description requirements:**
- Use third-person ("This skill should be used when...")
- Include WHAT it does and WHEN to use it
- Include specific trigger terms users would actually say
- Max 1024 characters

### 5. Update Catalog

Add entry to `CATALOG.md` under appropriate category with location, type, description, trigger terms, and resources.

### 6. Offer Deployment

Ask user about deployment:
- Personal: `cp -r skills/category/skill-name ~/.claude/skills/`
- Project: `cp -r skills/category/skill-name .claude/skills/`
- Package: `python scripts/package_skill.py skills/category/skill-name ./dist`

## Skill Structure

Official Anthropic structure:

```
skill-name/
├── SKILL.md (required - YAML frontmatter + instructions)
└── Bundled Resources (optional)
    ├── scripts/      - Executable Python/Bash code
    ├── references/   - Documentation loaded as needed
    └── assets/       - Templates/files for output
```

## Progressive Disclosure

Three-level loading system:
1. **Metadata** (name + description): Always in context (~100 words)
2. **SKILL.md body**: When skill triggers (<5k words recommended)
3. **Bundled resources**: As needed (unlimited)

Keep SKILL.md lean. Move detailed info to references/. Put output files in assets/.

## Writing Style

**Always use imperative/infinitive form:**
- "To accomplish X, do Y"
- "Use scripts/helper.py when..."
- "Consult references/api.md for details"

**Never use second person:**
- ~~"You should do X"~~
- ~~"If you need Y, you can..."~~

## Resource Guidelines

### scripts/
Executable code for deterministic operations. Include when same code is repeatedly rewritten.
- Examples: `rotate_pdf.py`, `transform_csv.py`, `generate_api.py`
- Can execute without loading into context

### references/
Documentation loaded into context as needed. Include for detailed info too long for SKILL.md.
- Examples: `api_docs.md`, `schema.md`, `workflow_guide.md`
- For large files (>10k words), include grep patterns in SKILL.md

### assets/
Files used in output (not loaded into context). Include templates, boilerplate, images, fonts.
- Examples: `template.pptx`, `hello-world/` directory, `logo.png`, `font.ttf`

## Trigger Terms by Skill Type

Include these in descriptions for better discoverability:
- **Code generation**: create, generate, scaffold, boilerplate, setup, initialize
- **Analysis**: analyze, check, review, audit, inspect, examine, evaluate
- **Refactoring**: refactor, restructure, clean up, organize, improve
- **Documentation**: document, generate docs, README, API docs, write guide
- **Testing**: test, coverage, unit test, integration test, e2e test
- **Debugging**: debug, troubleshoot, fix, resolve, diagnose, error

## Tool Restrictions

For readonly/analysis skills, use `allowed-tools` to avoid permission prompts:

```yaml
allowed-tools: Read, Grep, Glob, Bash
```

Common combinations:
- Analysis only: Read, Grep, Glob, Bash
- File operations: Read, Edit, Write, Bash
- Full access: Omit allowed-tools

## Quality Checklist

Before finishing, verify:
- [ ] Name is hyphen-case (lowercase, hyphens only, no consecutive hyphens)
- [ ] Description uses third-person voice
- [ ] Description includes specific trigger terms
- [ ] Description explains WHAT and WHEN (max 1024 chars)
- [ ] Instructions use imperative form (verb-first)
- [ ] Resources referenced in SKILL.md
- [ ] Example files deleted if not needed
- [ ] `allowed-tools` set if readonly
- [ ] CATALOG.md updated
- [ ] Validated: `python scripts/quick_validate.py skills/category/skill-name`

## Official Scripts

### init_skill.py
Initialize new skill with proper structure:
```bash
python scripts/init_skill.py skill-name --path skills/category
```

### quick_validate.py
Validate skill structure and frontmatter:
```bash
python scripts/quick_validate.py skills/category/skill-name
```

### package_skill.py
Package skill as distributable zip (validates first):
```bash
python scripts/package_skill.py skills/category/skill-name ./dist
```

## Categories

- **development**: Code creation, refactoring, debugging, architecture, patterns
- **data-analysis**: Data processing, visualization, statistics, analysis
- **automation**: Scripts, CI/CD, workflow automation, batch operations
- **documentation**: Docs generation, READMEs, API documentation, guides
- **testing**: Test creation, coverage analysis, test frameworks, QA
- **utilities**: General tools, formatters, converters, helpers

## Template Patterns

Choose based on skill structure:
- **Workflow-Based**: Sequential processes with clear steps
- **Task-Based**: Different operations/capabilities
- **Reference/Guidelines**: Standards, specifications, policies
- **Capabilities-Based**: Interrelated features

Mix patterns as needed for your specific skill.

## Key Files

- `.claude-instructions.md`: Detailed process for Claude to follow
- `scripts/`: Official Anthropic skill creation tools
- `CATALOG.md`: Inventory of all created skills
- `docs/skill-creation-guide.md`: Comprehensive creation guide
- `QUICKSTART.md`: User-facing quick start

## Remember

This factory uses **official Anthropic best practices** from the skill-creator skill:

1. Start with concrete examples (don't skip Step 1)
2. Plan resources before coding (Step 2)
3. Use init script for structure (Step 3)
4. Write imperatively, third-person descriptions (Step 4)
5. Include specific trigger terms (Step 4)
6. Update catalog (Step 5)
7. Validate before deploying (Step 6)
8. Iterate based on real usage

These practices ensure skills follow Anthropic's official standards and work reliably.
