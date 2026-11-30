# Contributing to Spike2 Coding Skill

Thank you for helping improve this skill! This document explains how to contribute effectively.

## Ways to Contribute

### 1. Add New Patterns
Found a useful Spike2 script pattern not covered? Add it to `references/common-patterns.md`:
- Include a clear description of the use case
- Provide complete, runnable code
- Explain key functions used
- Link to any relevant manual sections

### 2. Improve Function Documentation
- Add missing functions to `references/function-reference.md`
- Fix incorrect signatures
- Add parameter descriptions
- Include version availability notes

### 3. Add Real-World Examples
- Complete script examples in `examples/` folder (create if needed)
- Annotated scripts showing best practices
- Scripts for specific domains (sleep, epilepsy, behavior, etc.)

### 4. Improve AI Usability
- Add more explicit instructions for AI assistants
- Include "prompt templates" for common tasks
- Document common pitfalls and how to avoid them

### 5. Translations
- Translate documentation to other languages
- Spanish, Catalan, French, German, Chinese, Japanese are high priority

## Contribution Process

1. **Fork** the repository
2. **Create a branch**: `git checkout -b feature/amazing-pattern`
3. **Make changes** following the style guide below
4. **Test** your changes by using the skill locally
5. **Submit a PR** with a clear description

## Style Guide

### Markdown Files
- Use ATX headers (`#`, `##`, `###`)
- Code blocks with language: `` ```spike2 ``
- Tables for structured data
- Relative links for internal references

### Spike2 Code Examples
```spike2
' Use single quotes for comments
var myVar% := 10;     ' Hungarian notation for types
const MY_CONST := 3.14;

proc MyProc()
    var localVar;
    ' 4-space indentation
    return;
end;
```

### Function Reference Entries
```markdown
## FunctionName()
**Signature**: `Func FunctionName(arg1, arg2%, arg3$)`
**Category**: Channel Operations
**Description**: Brief one-line description.
**Parameters**:
- `arg1` (real) — Description
- `arg2%` (int) — Description
- `arg3$` (string) — Description
**Returns**: Description of return value
**Example**: `var h% := FunctionName(1.0, 2, "test");`
**Since**: Spike2 v6.03
```

## Adding a New Pattern

1. Create a new section in `common-patterns.md` with:
   - Descriptive title
   - Use case explanation
   - Complete working code
   - Key functions table
   - Variations/tips

2. Update the table of contents

3. Test the pattern works in actual Spike2

## Testing Your Changes

```bash
# Copy to local skills directory
cp -r spike2-coding ~/.claude/skills/spike2-coding-test

# In Claude Code, test with:
# /spike2-coding-test
# Then ask for a script using your new pattern
```

## Reporting Issues

Use GitHub Issues for:
- Bug reports (incorrect function signatures, broken patterns)
- Feature requests (missing functions, new pattern categories)
- Documentation improvements
- Spike2 version compatibility notes

## Code of Conduct

- Be respectful and constructive
- Focus on technical accuracy
- Cite sources (manual version, script origin)
- Help others learn

---

**Questions?** Open a GitHub Discussion or Issue.