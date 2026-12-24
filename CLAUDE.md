# ai-psychosis

This repo is a Claude plugin marketplace. Each skill is its own plugin.

## Adding a skill

When you add a skill at `skills/<name>/SKILL.md`, also add an entry for it to `plugins` in `.claude-plugin/marketplace.json`. Without an entry, the skill does not show up to install.

```json
{
  "name": "<name>",
  "description": "One short sentence.",
  "source": "./skills/<name>",
  "strict": false,
  "skills": ["./"]
}
```

Use the same `<name>` for the folder, the `name` in `SKILL.md`, and the entry. If you rename or remove a skill, update its entry too.

Run `claude plugin validate .` before you commit.
