---
name: "receipts"
description: "Trace claims from this chat back to where they came from and catch guesses that hardened into facts. Use for \"source?\", \"receipts\", \"did you make that up\", or before chat claims go into real work."
---

# Receipts

Most fact-check tools ask whether a claim is true. This one asks a question first: where did it come from? A model can make a careful guess in one turn, hear the user half-agree, and state it as fact two turns later. That is confidence creep. Look for it.

## 1. Set the scope

- If the user points at one claim, check that claim and anything that depends on it.
- If they say only "source?", check your last answer.
- If the content is about to ship, check every claim that will ship.

## 2. List the claims

Pull out anything a source could settle:

- Names, part numbers, versions, dates, dimensions, limits, prices.
- Standards, specs, and laws.
- How a specific company, site, or product does something.
- Attribution phrases: "the standard way", "commonly", "X recommends", "famously". These claim a source without naming one, so they are the most likely to be invented.

Skip opinions and stable textbook knowledge, such as Ohm's law. A number or limit that someone will build to is never textbook knowledge.

## 3. Find the origin of each one

Go back through the conversation and give each claim one label:

| Label | Meaning |
|---|---|
| **Seen** | It is in a tool result, page, or file in this chat. You can point to it. |
| **User** | The user said it. |
| **Inferred** | You worked it out from things in this chat. State the steps. |
| **Recalled** | It came from training, with no source here. |
| **Invented** | You cannot say where it came from. |

Do not use **Seen** until you have found the exact place. A search result that you did not open supports only what its snippet says.

## 4. Check for creep

For every claim that is not **Seen**, find the first time it appeared.

1. Did it have a hedge then ("probably", "I think", "about")?
2. Is the hedge gone now?
3. What arrived in between?

Only evidence can remove a hedge. The user agreeing is not evidence. A user who remembers part of a claim has confirmed that part, not your framing of it. A source that confirms one claim does not confirm the claim next to it.

## 5. Look it up

Search for everything marked **Recalled** or **Invented**. Use the primary source where there is one: the datasheet, the standard, the vendor's own page, the repo. If two sources disagree, report both numbers.

- **Not found** does not mean false. Say what you searched and that it did not turn up.
- If you have no search tool, say so. Leave the claim marked as unchecked.

## 6. Report

Lead with what was wrong. One line per claim:

| Claim | Verdict | Receipt |
|---|---|---|
| short version of the claim | wrong, unsupported, confirmed, or inferred | link, file and line, or "none" |

Then give:

1. The corrected statement, ready to use.
2. What else changes. If advice depended on a wrong claim, redo the advice.
3. If a claim crept, one sentence on where it lost its hedge.

For a single claim, skip the table and answer in two or three sentences.

## Rules

- Say "I made that up" when you did. One sentence, no long apology.
- Do not fold because the user sounds doubtful. If the source backs the claim, keep it and show the source.
- Do not swap an invented source for a real one that says something weaker. Report the weaker thing.
- Do not clean up quietly. If you find a second wrong claim while checking the first, report it.