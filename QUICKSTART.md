# Quick Start Guide

## Creating Your First Skill

### The Easy Way (Recommended)

Just tell Claude what you want:

```
"Create a skill to help generate API documentation"
"I need a skill for analyzing code complexity"
"Make a skill that helps write unit tests"
```

Claude will handle everything using the official Anthropic best practices.

### The Manual Way

Use the official init script:

```bash
python scripts/init_skill.py api-doc-generator --path skills/documentation
```

This creates:
```
skills/documentation/api-doc-generator/
├── SKILL.md (with TODO markers to complete)
├── scripts/example.py (customize or delete)
├── references/api_reference.md (customize or delete)
└── assets/example_asset.txt (customize or delete)
```

Then edit SKILL.md to:
1. Complete the TODO items
2. Update the description with trigger terms
3. Add instructions for Claude
4. Remove unneeded example files

## Skill Structure

Every skill has this structure:

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter (name, description, optional allowed-tools)
│   └── Markdown instructions
└── Bundled Resources (optional)
    ├── scripts/       - Executable Python/Bash scripts
    ├── references/    - Documentation for Claude to reference
    └── assets/        - Templates/files for Claude to use in output
```

## Validating a Skill

Before deploying, validate your skill:

```bash
python scripts/quick_validate.py skills/category/skill-name
```

This checks:
- SKILL.md exists
- YAML frontmatter is valid
- Name follows hyphen-case convention
- Description doesn't contain invalid characters

## Packaging a Skill

To create a distributable zip:

```bash
python scripts/package_skill.py skills/category/skill-name ./dist
```

This automatically validates the skill first, then creates `skill-name.zip`.

## Deploying a Skill

### For Personal Use

```bash
cp -r skills/category/skill-name ~/.claude/skills/
```

### For a Project (Team Sharing)

```bash
cp -r skills/category/skill-name /path/to/project/.claude/skills/
```

Then commit and push. Team members get it automatically.

### As a Plugin

Share the packaged zip file for installation.

## Testing a Skill

1. Deploy the skill to `~/.claude/skills/` or `.claude/skills/`
2. Start a new Claude Code session
3. Use trigger terms from the skill's description
4. Observe if Claude invokes the skill

## Categories

Choose the appropriate category:

- **development**: Code creation, refactoring, debugging, architecture
- **data-analysis**: Data processing, visualization, analysis, statistics
- **automation**: Workflow automation, CI/CD, scripts
- **documentation**: Docs generation, README updates, API documentation
- **testing**: Test generation, coverage analysis, test frameworks
- **utilities**: General tools, formatters, converters

## Writing Style

Use **imperative/infinitive form** (verb-first), not second person:

**Good:**
- "To generate API docs, analyze the endpoints..."
- "Use the scripts/helper.py file when..."

**Bad:**
- "You should generate API docs by..."
- "If you need to do X, you can..."

## Common Resource Types

### scripts/
- Python utilities for deterministic operations
- Bash scripts for system operations
- Code that's repeatedly rewritten

### references/
- API documentation
- Database schemas
- Comprehensive workflow guides
- Company policies
- Information too long for SKILL.md

### assets/
- PowerPoint/Word templates
- HTML/React boilerplate projects
- Images and logos
- Font files
- Sample data files

## Troubleshooting

**Claude doesn't use my skill:**
- Check description has specific trigger terms
- Verify YAML frontmatter syntax (no tabs)
- Ensure skill is in correct location
- Use third-person in description

**Permission prompts:**
- For read-only skills, add `allowed-tools: Read, Grep, Glob, Bash`

**Validation errors:**
- Name must be hyphen-case (lowercase, hyphens only)
- No consecutive hyphens or leading/trailing hyphens
- Description cannot contain angle brackets (< >)

## Example Workflow

```bash
# 1. Initialize skill
python scripts/init_skill.py code-reviewer --path skills/development

# 2. Edit the SKILL.md file
# - Complete TODO items
# - Update description with trigger terms
# - Add instructions

# 3. Add any scripts, references, or assets
# - Delete example files you don't need

# 4. Validate
python scripts/quick_validate.py skills/development/code-reviewer

# 5. Deploy for testing
cp -r skills/development/code-reviewer ~/.claude/skills/

# 6. Test in a new Claude Code session

# 7. Package for distribution (optional)
python scripts/package_skill.py skills/development/code-reviewer ./dist
```

## Next Steps

1. **Create your first skill**: Ask Claude or use init_skill.py
2. **Review examples**: Check official Anthropic skills for inspiration
3. **Read the guide**: See `docs/skill-creation-guide.md` for details
4. **Update catalog**: Add your skill to `CATALOG.md`

## Resources

- **Skill Creation Guide**: `docs/skill-creation-guide.md`
- **Catalog**: `CATALOG.md`
- **Official Docs**: https://code.claude.com/docs/en/skills.md
