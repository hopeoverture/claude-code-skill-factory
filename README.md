# Claude Code Skills Factory

A structured workspace for creating, organizing, and managing Claude Code skills using official Anthropic best practices.

## Structure

```
skills-factory/
├── README.md (this file)
├── QUICKSTART.md (quick start guide)
├── CLAUDE.md (guidance for Claude Code)
├── CATALOG.md (inventory of created skills)
├── skills/ (organized by category)
│   ├── development/
│   ├── data-analysis/
│   ├── automation/
│   ├── documentation/
│   ├── testing/
│   └── utilities/
├── scripts/ (official Anthropic skill tools)
│   ├── init_skill.py (initialize new skill)
│   ├── package_skill.py (package skill as zip)
│   └── quick_validate.py (validate skill structure)
└── docs/ (additional documentation)
```

## Usage

### Method 1: Ask Claude (Recommended)

Simply describe the skill you want to create to Claude, and it will:
1. Generate the SKILL.md file with proper frontmatter
2. Create the official structure (scripts/, references/, assets/)
3. Organize it into the appropriate category
4. Update the catalog
5. Offer deployment options

### Method 2: Use Init Script

```bash
python scripts/init_skill.py my-skill-name --path skills/development
```

Then edit the generated SKILL.md and supporting files.

## Skill Structure

Each skill follows the official Anthropic structure:

```
skill-name/
├── SKILL.md (required - with YAML frontmatter)
└── Bundled Resources (optional)
    ├── scripts/          - Executable code (Python/Bash/etc.)
    ├── references/       - Documentation loaded as needed
    └── assets/           - Files used in output (templates, images, etc.)
```

## Progressive Disclosure

Skills use a three-level loading system:
1. **Metadata** (name + description) - Always in context
2. **SKILL.md body** - When skill triggers
3. **Bundled resources** - As needed by Claude

## Deploying Skills

**For Personal Use:**
```bash
cp -r skills/category/skill-name ~/.claude/skills/
```

**For Project/Team Use:**
```bash
cp -r skills/category/skill-name /path/to/project/.claude/skills/
```

**For Plugin Distribution:**
```bash
python scripts/package_skill.py skills/category/skill-name ./dist
```

## Available Skills

### Development
(Skills will be listed here as they're created)

### Data Analysis
(Skills will be listed here as they're created)

### Automation
(Skills will be listed here as they're created)

### Documentation
(Skills will be listed here as they're created)

### Testing
(Skills will be listed here as they're created)

### Utilities
(Skills will be listed here as they're created)

## Official Scripts

### init_skill.py
Initialize a new skill with proper structure and templates:
```bash
python scripts/init_skill.py skill-name --path skills/category
```

### quick_validate.py
Validate a skill's structure and frontmatter:
```bash
python scripts/quick_validate.py skills/category/skill-name
```

### package_skill.py
Package a skill as a distributable zip file (validates first):
```bash
python scripts/package_skill.py skills/category/skill-name ./dist
```

## Best Practices

1. **Clear Names**: Use lowercase, hyphens, descriptive (e.g., `api-doc-generator`)
2. **Specific Descriptions**: Include trigger terms and scenarios
3. **Stay Focused**: One capability per skill
4. **Progressive Disclosure**: Use references/ and assets/ for supporting files
5. **Imperative Form**: Write instructions using verb-first language
6. **Validate**: Run quick_validate.py before deploying

## Quick Reference

**SKILL.md Frontmatter Format:**
```yaml
---
name: skill-name
description: What this skill does and when to use it. Include specific trigger terms.
allowed-tools: Read, Grep, Glob  # Optional - for readonly skills
---
```

**Required:**
- `name`: lowercase, hyphens, max 64 chars
- `description`: clear triggers, max 1024 chars, use third-person

**Optional:**
- `allowed-tools`: Restrict tool access for readonly skills
- `scripts/`: Executable code
- `references/`: Documentation loaded as needed
- `assets/`: Templates and files for output

## Resources

- **Official Skill Creator**: Available as Claude Code plugin
- **Documentation**: See `docs/skill-creation-guide.md`
- **Quick Start**: See `QUICKSTART.md`
- **Catalog**: See `CATALOG.md`
