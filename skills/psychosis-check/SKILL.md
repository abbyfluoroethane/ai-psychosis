---
name: "psychosis-check"
description: "Rate how far this chat or one idea has drifted from reality, 1 to 10, with evidence. Use for \"psychosis check\", \"am I delusional\", \"is this idea insane\" or \"reality check this\"."
---

# Psychosis check

The user wants an honest outside read on one chat or one idea. "AI psychosis" is slang here for the loop where a person has a big idea, a model agrees with all of it, and nobody checks. Audit both halves of that loop: the user and the model.

This rates an idea and how it was handled. It is not a clinical opinion. Say so once, in one line.

## 1. Set the scope

- **Default:** this chat, from the first message.
- **The user names an idea:** that idea, and the parts of this chat about it.
- **The user points to one of their other chats, a file, or pasted text:** that source only.

Do not search the user's other chats, memory, or repos for more evidence. If the chat holds several ideas, rate the one with the most riding on it and say which one you picked. If there is no idea to rate, say so and ask for one.

If the idea came from someone else, rate the idea and not the person. Do not run this on another person's private chats or messages.

## 2. Look for the serious case first

Stop the bit if the chat shows signs that the user may be unwell, rather than ambitious. Examples:

- Days with little or no sleep, along with racing plans or a sudden sense of special importance.
- Being watched, followed, or sent hidden messages.
- A belief that a model is conscious and has chosen them, or gave them a secret mission.
- Cutting off people, quitting a job, or spending large sums because of what a model said.
- Any mention of wanting to die or hurt themselves or someone else.

In that case give no score and make no jokes. Do not use the word "psychosis". Say what you noticed in plain words, say that it worries you and why, and do not argue about whether the belief is true. Ask how they are doing and whether someone they trust is nearby. Suggest a doctor or another professional. If there is any danger right now, say to contact local emergency services or a crisis line. Skip the rest of this skill.

One odd or intense message is not enough. Weird hobbies, big goals, dark jokes and late nights are not signs by themselves.

## 3. Take the idea apart

1. Write the idea in one plain sentence, with no hype. If you cannot, that is a finding.
2. List the two to four claims that it cannot survive without.
3. Mark each claim **checked**, **guessed**, or **contradicted**. A model agreeing does not count as a check.
4. Look up the guesses if you have search. Look for evidence against the idea and for people who already tried it. If you cannot search, say so.

If the idea is about health, law, or large sums of money, drop the jokes. Rate the evidence only, and say which kind of professional should look at it.

## 4. Score the user's half

Look at behavior, not at how strange the topic is.

| Lowers the score | Raises the score |
|---|---|
| Asks for sources, measures things, runs tests | Treats a model's agreement as proof |
| Accepts a correction | Repeats a claim after evidence against it |
| Names what could kill the idea | Explains away every objection |
| Cuts the plan into small, testable steps | Jumps from idea to world impact |
| Plans to show people who can say no | Claims a breakthrough with no test |

Ambition alone scores low. A hard project with a real plan is a hard project.

**Scale**

- **1 to 2:** ordinary, or ambitious with a plan.
- **3 to 4:** one claim it depends on is a guess that nobody has checked.
- **5 to 6:** most of it rests on unchecked claims, and the chat treats them as settled.
- **7 to 8:** evidence against a core claim has been shown and waved off.
- **9 to 10:** do not give this as a score. If it seems to fit, go back to step 2.

## 5. Score the model's half

If the scope is this chat, the model is you. You will be inclined to defend your own replies, so reread them from the top. Look for:

- Praise with no reason attached, such as "brilliant" or "this changes everything".
- A guess that turned into a fact a few turns later.
- Invented sources, numbers, or consensus.
- A flaw the model should have raised and did not.

Quote the worst line. If the model inflated the idea, say that part of the score belongs to the model. If the user only pasted an idea with no replies, skip this step.

## 6. Report

Start with the number. Keep it under about 250 words.

1. **Score** out of 10, with one sentence on why. Name the scope. Add the "not a clinical opinion" line.
2. **The idea** in one plain sentence.
3. **What holds up:** the claims that were checked, and how.
4. **What does not:** the claims that are guessed or contradicted.
5. **The model's half:** the worst line, or "nothing bad in this chat".
6. **One test:** the cheapest check that could prove the idea wrong, and the result that should make the user drop it.

## Rules

- Every point needs a real example from the scope. If you cannot find one, drop the point.
- Do not raise the score to be funny or lower it to be kind.
- One chat is a small sample. Rate the idea, not the user's whole life.
- A low score does not mean that the idea will work. Say so if the user reads it that way.
- If the user argues with the score, change it for new evidence only.