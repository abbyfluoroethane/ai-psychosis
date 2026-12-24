# ai-psychosis

My Claude system prompt, and some skills that came out of using Claude an unhealthy amount.

## Skills

| Skill | About | Trigger |
|---|---|---|
| [psychosis-check](skills/psychosis-check/SKILL.md) | Rates how far a chat or an idea has drifted from reality, and checks whether the model hyped it. Not a clinical tool. | "psychosis check" |
| [receipts](skills/receipts/SKILL.md) | Traces claims back to where they came from. Finds guesses that turned into facts. | "source?" |
| [agent-brief](skills/agent-brief/SKILL.md) | Turns a chat into a brief for a coding agent. Separates what was checked from what was guessed. | "write a prompt for Claude Code" |
| [inbox-cleanup](skills/inbox-cleanup/SKILL.md) | Sorts and clears a full inbox, unsubscribes, and helps retire an old address. Needs a mail connector or a browser. | "clean my inbox" |
| [draft-audit](skills/draft-audit/SKILL.md) | Audits a blog post or essay and keeps the author's voice. | "audit this post" |
| [ste](skills/ste/SKILL.md) | Writes procedures and safety text in Simplified Technical English. Based on ASD-STE100, not a compliance check. | "ste" |

These are new and have not been tested yet. Read a skill before you install it, and try `inbox-cleanup` on something small first.

## Install

### From the marketplace

This repo is a plugin marketplace. Add it once, then install the skills you want.

**Claude Code:**

```
/plugin marketplace add abbyfluoroethane/ai-psychosis
/plugin install receipts@ai-psychosis
```

Swap `receipts` for any skill name in the table.

**Claude app:** go to Plugins > Add > Add marketplace and enter `abbyfluoroethane/ai-psychosis`. Then add the skills you want.

### By hand

**Claude Code:** copy the skills you want into your skills folder.

```sh
git clone https://github.com/abbyfluoroethane/ai-psychosis
mkdir -p ~/.claude/skills
cp -r ai-psychosis/skills/receipts ~/.claude/skills/
```

**Claude app:** zip one skill folder, then upload the zip as a skill.

## License

MIT. See [LICENSE](LICENSE).
