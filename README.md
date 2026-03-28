# Clean Coding AI Skills

A collection of 40 AI-powered clean coding skills for [Claude Code](https://claude.ai/code), based on Robert C. Martin's *Clean Code* principles.

These skills teach Claude Code to apply clean coding practices when writing, reviewing, and refactoring code.

## Installation

Copy the skill directories into your Claude Code skills folder:

```bash
# Copy all skills
cp -r clean-code-* ~/.claude/skills/
```

Or symlink individual skills:

```bash
# Symlink a specific skill
ln -s $(pwd)/clean-code-intention-revealing-names ~/.claude/skills/
```

## Skills

### Naming (9 skills)
| Skill | Description |
|-------|-------------|
| `clean-code-variable-names` | Overview of Clean Code naming principles |
| `clean-code-intention-revealing-names` | Names that explain why, what, and how |
| `clean-code-meaningful-distinctions` | Avoid noise words like Manager, Handler, Info |
| `clean-code-pronounceable-names` | Use names you can say out loud |
| `clean-code-searchable-names` | Make names greppable |
| `clean-code-avoid-disinformation` | Names must accurately reflect contents |
| `clean-code-avoid-encodings` | No Hungarian notation or type prefixes |
| `clean-code-avoid-mental-mapping` | No abbreviations requiring decoding |
| `clean-code-variable-proximity` | Declare variables close to usage |

### Functions (14 skills)
| Skill | Description |
|-------|-------------|
| `clean-code-extract-small-functions` | Functions should be 5-10 lines |
| `clean-code-functions-short` | Small functions tell a story |
| `clean-code-functions-do-one-thing` | Single responsibility |
| `clean-code-functions-tell-a-story` | Readable function flow |
| `clean-code-functions-abstraction-levels` | Consistent abstraction levels |
| `clean-code-abstraction-levels` | Top-down narrative |
| `clean-code-functions-switch-statements` | Bury switches in factories |
| `clean-code-bury-the-switch` | Polymorphism over switch |
| `clean-code-functions-side-effects` | Honest functions |
| `clean-code-side-effects` | No hidden side effects |
| `clean-code-functions-arguments` | Zero arguments is ideal |
| `clean-code-single-argument-reasons` | Ask, transform, or handle events |
| `clean-code-reduce-argument-count` | Fewer arguments, clearer intent |
| `clean-code-argument-pairs-triads` | Cohesive pairs, cautious triads |

### Comments (9 skills)
| Skill | Description |
|-------|-------------|
| `clean-code-redundant-comments` | Avoid restating what code says |
| `clean-code-dont-comment-rename-extract` | Refactor instead of commenting |
| `clean-code-comments-apologize-for-structure` | Fix the code, not the comments |
| `clean-code-comments-decay` | Comments become lies over time |
| `clean-code-comments-communicate` | Clear, relevant, readable comments |
| `clean-code-comments-tell-why` | Explain why, not what |
| `clean-code-comments-clarify-not-confuse` | Be specific and obvious |
| `clean-code-protective-comments` | Warnings and amplification |
| `clean-code-git-handles-comments` | Delete commented-out code |

### Design & Structure (5 skills)
| Skill | Description |
|-------|-------------|
| `clean-code-command-query-separation` | Commands change state, queries return answers |
| `clean-code-exceptions-over-error-codes` | Prefer exceptions, extract try/catch bodies |
| `clean-code-expose-behavior-not-data` | Hide structure, expose behavior |
| `clean-code-dry-principle` | Don't Repeat Yourself |
| `clean-code-docs-vs-comments` | Internal vs external audiences |

### Formatting & Process (3 skills)
| Skill | Description |
|-------|-------------|
| `clean-code-vertical-ordering` | Top-down function ordering |
| `clean-code-simplest-formatting-rules` | Vertical spacing and indentation |
| `clean-code-messy-first-draft` | Write messy first, then refactor |

## License

MIT
