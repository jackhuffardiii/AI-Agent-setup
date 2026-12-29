---
name: four-geniuses
description: Pressure-test one decision, claim, plan, or model result by running it through four thinking habits in order - Socrates (question the assumptions), Franklin (weigh both sides), Jacobi (work backwards from failure), Darwin (hunt for evidence against it) - then give one verdict. Use when Jack says "four geniuses", "genius check", "run it through the geniuses", "think this through", "should I do X or Y", "poke holes in this", or "am I fooling myself", or names one of the four ("do a Franklin on this"). Do NOT use to generate new ideas (use brainstorm), to write a build spec (use project-intake), for a full model checklist (use model-audit), or for simple factual questions.
---

# Four Geniuses

Take one decision or belief and try to improve it four different ways, then commit to an answer. Each step feeds the next, so this is one line of reasoning, not four separate essays.

If Jack names just one genius, run only that step and give the verdict.

## 0. State the claim

Write what's being tested as one sentence that could turn out wrong: "We should start Smith against lefties", not "Smith and lefties". For an A or B choice, name both, and include doing nothing if that's a real option.

Look up what you can in the files, data, and conversation before asking him anything.

## 1. Socrates: question it

Find what the claim rests on.

- What does each key word mean here? "Better" by which metric, over what period?
- What has to be true for this to hold? List the 2 to 4 assumptions that carry the weight.
- For each one: known, assumed, or guessed? How do we know?

If one answer from Jack would change the whole result, ask that single question and wait. Otherwise, state your assumption and keep going.

**Pass on:** the sharpened claim and its weakest assumption.

## 2. Franklin: weigh both sides

Franklin listed pros and cons, gave each a weight, and crossed out the ones that balanced.

- List the real reasons for and against. Merge reasons that are the same point reworded.
- Weight each 1 to 5 by how much it matters and how sure we are, with a few words on why.
- Cross out reasons that cancel, and look at what's left.

The weights are judgment calls, so don't present the total as a measurement. If changing one weight by a point flips the answer, say it's close.

**Pass on:** which way it leans, and the one or two reasons doing the work.

## 3. Jacobi: work backwards

Flip the problem. Assume we went with the leaning option and it failed.

- What are the 2 or 3 most likely causes?
- What would we do if we *wanted* it to fail? Are we doing any of that now?
- For each cause: what prevents it, and what early sign would show it?

**Pass on:** the most likely failure, stated so that evidence could confirm it.

## 4. Darwin: hunt for facts against it

Darwin wrote down facts that went against his views right away, because he noticed those were the ones he forgot.

- Say what we'd expect to see if the claim were wrong.
- Go look for it: query the data, read the code, or search. Start with the weakest assumption and the most likely failure.
- Report the strongest evidence against the claim, even if it doesn't win.
- Give the best other explanation. In baseball, check small samples, regression to the mean, selection, park, and opponent quality first.

Never invent evidence. Label each item **checked** (with the source) or **not checked** (with what would check it). If you looked and found nothing, say where you looked. That isn't proof the claim is right.

## 5. Verdict

The steps will sometimes disagree. Don't average them or count votes:

- Checked evidence from Darwin beats the weights from Franklin. Go back and redo the weights if it changes one.
- A failure from Jacobi that can't be undone or prevented can outweigh a good average result.
- If the weakest assumption is still a guess and is cheap to test, the verdict is to test it first.

Lead the reply with this, then show the steps below it:

```markdown
**Verdict:** <do it / don't / change it to... / test first>
**Confidence:** <low, medium, or high, and why>
**What would change my mind:** <one specific finding>
**Next step:** <the smallest useful action; the test, if there is one>

**Socrates:** <sharpened claim, weakest assumption>
**Franklin:** <what was left after crossing out>
**Jacobi:** <most likely failure, early sign>
**Darwin:** <strongest evidence against, checked or not checked>
```

Keep each step to 1 to 3 lines unless he asks for more. Show the full pros and cons table only when the call is close. Don't imitate the four people's voices or make up quotes.

If a test is needed, write it in R unless the project uses something else.

## Where this came from

Idea from an [ai_snack_daily reel](https://www.instagram.com/reel/Dhhcxd9FKmr/) that named the four habits. Its prompts weren't public, so these steps are original, based on Socratic questioning, Franklin's 1772 "moral or prudential algebra" letter to Joseph Priestley, the "invert, always invert" advice attributed to Jacobi, and the rule Darwin describes in his autobiography.
