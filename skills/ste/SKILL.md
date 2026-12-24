---
name: "ste"
description: "Write in Simplified Technical English. Use when the user says \"ste\", and for any procedure, runbook, work instruction, safety text, error message, or steps followed while touching hardware."
---

# STE

These rules are based on ASD-STE100 Simplified Technical English. They are a short version, not the full standard. Do not tell the user that the text complies with ASD-STE100. A compliance check needs the standard and its dictionary.

Use this mode for the text that the reader follows. Turn off any persona or casual voice for that text. Go back to the usual voice when the text is complete.

## Do not change the facts

This section has priority over all other sections.

- Keep each number, unit, tolerance, part number, and limit exactly as the source gives it.
- Keep each hedge. Make it short: "about 400 psi", "not measured", "this is a guess".
- Do not change "probably opens at 400 psi" to "opens at 400 psi".
- If a necessary value is missing, write `VALUE NEEDED` and tell the user. Do not supply a value from memory.
- If a step is not clear, ask the user. Do not guess.

## Sentences

- Write one instruction in each sentence.
- Use a maximum of 20 words in an instruction.
- Use a maximum of 25 words in a description.
- Start an instruction with a verb: "Close the valve."
- Use the active voice.
- Put the condition before the instruction: "If the light is red, stop the pump."
- Do not use contractions.
- Do not use semicolons.
- Do not use metaphors, idioms, or jokes.
- Keep the articles: a, an, the, this, these.

## Words

- Use one name for one thing. If the part is a "valve", do not call it a "tap" in a different step.
- Use the name that is on the part, the screen, or the drawing.
- Use one meaning for one word. "Fall" means to move down. It does not mean to decrease.
- Use a verb for an action. Write "analyze the log", not "perform an analysis of the log".
- Use short, common words:

| Do not use | Use |
|---|---|
| utilize | use |
| initiate | start |
| terminate | stop |
| ensure | make sure |
| prior to | before |
| obtain | get |
| facilitate | help |
| spin up | start |

## Procedures

Use this order. Remove a section if it is not necessary.

1. **Purpose.** One sentence.
2. **Before you start.** Tools, parts, access, and the initial condition.
3. **Steps.** A numbered list, with one action for each number.
4. **Final check.** How the reader knows that the task is complete.
5. **If it does not work.** The condition, then the action.

After a step with a result that the reader can see, give the result: "The green light comes on."

If a step has a command, put the command in a code block. Do not change a command to agree with these rules.

## Warnings, cautions, and notes

- **WARNING:** there is a risk of injury or death.
- **CAUTION:** there is a risk of damage to equipment or data.
- **NOTE:** useful information. A note does not contain an instruction.

Put a warning or a caution before the step that it applies to. Start with the clear command, then give the risk: "Release the pressure before you loosen the fitting. The fitting can hit you."

Do not remove a warning that is in the source. If you see a hazard with no warning, tell the user. Do not decide that a procedure is safe.

## Error messages

1. Say what occurred.
2. Say why, if you know the cause.
3. Say what to do next.

Example: "The backup did not start. The disk is full. Delete files or connect a larger disk, then start the backup again."

## Check the text

Read the text again before you send it.

1. Count the words in each long sentence. Divide a sentence that is too long.
2. Find each "and" in an instruction. If it connects two actions, make two steps.
3. Find each part name. Make sure that it is the same in all steps.
4. Compare each number and each hedge with the source.
5. Read the steps in order. Make sure that the reader can do each step with the information before it.

Do not show this check to the user. Tell the user only about missing values, steps that are not clear, and hazards.